# Architecture

## Principles: build it as an AI lab, not just an app

1. **Workflow, not agent.** The pipeline is a fixed sequence of steps we control. Each step can be tested, timed and costed on its own, so when something fails we know which step failed.
2. **Every AI call goes through one gateway and is logged.** That log is our observability, our cost tracker and our training dataset.
3. **Every model can be swapped behind a contract.** Each step takes defined JSON in and returns defined JSON out. Replacing Opus with our own fine-tuned model is a config change plus an eval run, not a rewrite.

## System overview

```
 User (web app)
   │  context · brand profile · format · (optional) chosen templates
   ▼
 Next.js on Vercel ──► ORCHESTRATOR (workflow, one run per request)
                              │
  ┌─────────────┬─────────────┼──────────────┬────────────────┬──────────────┐
  ▼             ▼             ▼              ▼                ▼
 1 UNDERSTAND  2 RETRIEVE    3 WRITE ×N     4 FILTER + JUDGE  5 RENDER
 Haiku 5.5     pgvector +    Opus 5.5       Haiku: safety     image/carousel → inline
 → "brief"     bandit        (or our        Sonnet: rank      GIF/video → job queue →
                             model)         best 4            Modal worker (FFmpeg,
                                                              Remotion, ElevenLabs)
                              │
                MODEL GATEWAY: every call logged (prompt version,
                model, tokens, ₹ cost, latency, output)
   ▼
 Results shown (order randomised) → user picks / edits / downloads / shares / rates
   ▼
 DATA LAYER (Neon Postgres + pgvector, media in Blob/R2)
   requests · candidates · events · preference pairs · model versions
   ▼  (offline, Python)
 EVAL HARNESS ◄── golden set (hand-rated)
 TRAINING (Colab → Modal): SFT → reward model → DPO → GRPO
   ▼
 New model → shadow mode → A/B test → promote via gateway config
```

**Language split:**

- The product is TypeScript (Next.js).
- ML is Python: notebooks, training, and the render workers.
- The two sides talk only through the database and HTTP.

## Components

### A. Pipeline steps and their contracts

| Step | Input → Output | Model | Concept learned |
|---|---|---|---|
| 1. Understand | Free text + brand profile → `brief {insight, audience, tone, tension, avoid[], language}` | Claude Haiku 5.5, structured output | Extraction, schemas, small models for narrow jobs |
| 2. Retrieve | Brief → 6–10 candidate templates | Embeddings + pgvector, then a bandit | Embeddings, semantic and hybrid search, exploration |
| 3. Write | Brief + template notes + 5 retrieved top-rated examples → N caption sets | Claude Opus 5.5 | Prompting, few-shot, sampling diversity |
| 4a. Safety | Candidates → pass/flag + reason | Claude Haiku 5.5 + hard rules | Classifiers, precision vs recall |
| 4b. Judge | Passing candidates (rendered) → ranking | Claude Sonnet 5.5, with vision | LLM-as-judge, rubrics, judge bias |
| 5. Render | Chosen captions → image / carousel / GIF / video | Code; TTS for video | Async systems, media pipelines |

**The first learning flywheel needs no training.** Once memes are rated, the best ones become few-shot examples for similar briefs. Quality improves from data before any model is trained. This is the trade-off between in-context learning and fine-tuning.

### B. Template library

- Each template is a row holding:
  - the image or clip and its slot positions;
  - notes on its **meaning, joke structure, emotion, best-for, avoid-for and tone**, drafted by Opus with vision and reviewed by a human;
  - an embedding of those notes.
- GIF templates also store timed "beats", e.g. "the reaction lands at 1.2 s". Video uses stock clips tagged the same way.
- Every template has a **licence field**: original, licensed or personal-only. Brand mode filters on it.

### C. Model gateway

`ai.call(step, input)`:

1. reads which model and prompt version this step uses (config);
2. calls the model;
3. validates the output against the schema;
4. retries or falls back on failure;
5. logs everything.

Prompts are versioned files in the repo.

The gateway also supports **shadow mode**: a new model runs alongside the live one, users never see its output, and the two are compared.

### D. Template selection as a contextual bandit (RL from day one)

- **Reward:** the user picks or downloads a meme made from that template.
- **Policy:** Thompson sampling over templates, conditioned on the brief type.
- **Concepts:** reward, policy, exploration vs exploitation, regret. This is the simplest real reinforcement learning, and it learns from live traffic.

### E. Render workers

- **Image and carousel:** rendered inside the request with Satori/Sharp, in about 1 s.
- **GIF and video:** too heavy for Vercel functions. The flow:
  1. A job row is written to Postgres.
  2. A Modal Python worker (FFmpeg, Remotion, ElevenLabs) renders it and uploads to storage.
  3. The job is marked done.
  4. The UI polls and shows progress.
- Jobs are idempotent and retried on failure.

### F. Data model

| Table | Holds |
|---|---|
| `users`, `brands` | Accounts; brand profile (voice, words to avoid, product facts) |
| `templates` | Media, slots, notes, embedding, licence, format |
| `requests` | Context, brief, format, language |
| `candidates` | Every generated caption set: model, prompt version, safety result, judge score, shown position |
| `events` | Shown, picked, edited (before and after text), downloaded, shared, rated, regenerated |
| `pairs` | Derived "A beats B" preferences: the RL training data |
| `ai_calls` | Gateway log: tokens, ₹ cost, latency, errors |
| `golden_set`, `ratings` | Hand-rated evaluation examples |
| `model_versions`, `experiments` | What's live, what's in shadow, A/B results |

**Store the losers too.** Candidates that were filtered or not picked are exactly what preference training needs.

### G. Eval harness (Python, run before every change)

- **Golden set:** about 200 briefs across formats, industries and tones. It has a frozen test split that nobody tunes on.
- **Metrics:**
  - judge win-rate vs the current model;
  - agreement between the judge and human ratings;
  - safety pass rate;
  - diversity;
  - cost and latency.
- **Rule:** nothing ships unless it wins on the golden set.

### H. Training pipeline (offline)

| Rung | Data needed | Concept |
|---|---|---|
| SFT (LoRA on an ~8B open model) | ~1–2k good caption sets | Fine-tuning, distillation, overfitting |
| Reward model | ~3–5k preference pairs | Learning human taste, calibration |
| DPO | The same pairs | Preference optimisation without an RL loop |
| GRPO | Reward model + prompts | Policy-gradient RL, reward hacking, KL penalty |

- **Tools:** Unsloth + Hugging Face TRL, in Colab first and on Modal for bigger runs.
- **Serving:** Together, Fireworks or Modal, plugged in through the gateway.
- **Rule:** our model replaces Opus only when it wins on the golden set.

## Failure modes to study on purpose

1. **Reward hacking:** under GRPO, the model learns what the scorer likes (shock humour, a repeated format) rather than what's funny.
2. **Judge bias:** the judge prefers longer captions, its own style, or the first option.
3. **Feedback loops:** the bandit and retrieved examples converge on a few templates. Track diversity.
4. **Position and presentation bias** in pick data. Randomise the order and log the position.
5. **Cold start:** new templates and new users have no data.
6. **Drift:** meme culture moves monthly, so models go stale.
7. **Eval leakage:** golden-set items end up in training data or few-shot examples.
8. **Safety vs funny:** a filter that's too tight makes jokes bland. Measure both together.
