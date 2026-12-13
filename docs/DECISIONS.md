# Decisions

## Decided

| Date | Decision |
|---|---|
| 2026-12-13 | Formats: image + text, carousel, GIF, short video with voice |
| 2026-12-13 | Campaign pack (one brief → every format and size) is **skipped** |
| 2026-12-13 | Visuals are assembled by code in v1; generative visual models are optional later |

## Trade-offs (current recommendations)

| Decision | Options | Recommendation | Why / what we learn |
|---|---|---|---|
| Pipeline shape | One big prompt · multi-step workflow · agent | Workflow | Debuggable and measurable per step |
| Generate one vs many | 1 output · N candidates + rank | N = 8–12, show 4 | "Generate then select" lifts quality and creates preference data for free |
| Template choice | LLM picks · embeddings · hybrid + bandit | Embeddings shortlist → bandit | Cheap, explainable, learns from traffic |
| Judge | Same model as writer · different model · humans | Different model, calibrated against human ratings | Avoids self-preference bias; measures judge–human agreement |
| Judge style | Score each 1–10 · compare pairs | Compare pairs | LLMs judge comparisons more reliably than absolute scores |
| Improvement path | Better prompts · retrieved examples · fine-tune | In that order | Fine-tune only when the cheaper levers stall |
| Feedback signal | Explicit 😂 · implicit (pick, download, share, edit) | Both, implicit weighted higher | Explicit feedback is sparse; implicit is noisy but plentiful |
| Position bias | Fixed order · randomised | Randomise and log the position | Otherwise "picked" partly means "shown first" |
| DPO vs GRPO | Offline · online RL | DPO first, GRPO as the experiment | DPO is stable and cheap; GRPO teaches RL dynamics |
| Heavy rendering | Vercel · Remotion Lambda · Modal | Modal | Python, GPUs available, same place as training |
| Job queue | Postgres table · managed queue | Postgres table | Simple, transparent; can be swapped later |
| Text model | Opus · Sonnet · own model | Opus writes, Sonnet judges, until our model wins | Quality first, then cost |
| TTS | ElevenLabs · Sarvam · open source | ElevenLabs (+ Sarvam for Indian languages) | Buy where building teaches little |

## Open questions

1. **Who comes first: brands or everyone?** Leaning: free for everyone (fast preference data), with brand mode as the paid layer.
2. **Template library:** famous templates (viral but legally risky for brands), originals (safe, more work), or both split by tier?
3. **Name:** keep "The Meme Project", or brand it?
4. **Hindi / Hinglish at launch?** This affects the voice provider and the prompts.

## Risks

- **Copyright:** most famous meme images and GIFs come from copyrighted photos, film and TV. That's a real risk for commercial brand use.
- **Brand safety:** humour drifts toward offensive content. A hard safety filter is needed: no real people, no tragedies, no punching down.
- **Trademarks:** never put other brands' names or logos in a brand's meme.
- **Voice:** stock TTS voices only, never a cloned real person.
