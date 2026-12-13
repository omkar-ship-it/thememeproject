# Roadmap

Each phase ships something real and teaches one set of ideas. Training phases (6+) need real user data: roughly 1–2k picks before SFT.

| Phase | Weeks | Ships | Learn |
|---|---|---|---|
| 0 · Foundations | 1–2 | 30 annotated templates; golden set v1 (100 hand-rated memes) | Problem framing, eval-first thinking |
| 1 · Image MVP | 3–5 | Understand → retrieve → write → judge → render; gateway logging; event capture | Prompting, embeddings, LLM-as-judge, structured output |
| 2 · Carousel + flywheel | 6–7 | Carousels; retrieved top-rated examples; safety filter | In-context learning, classifiers |
| 3 · Bandit | 8 | Thompson sampling for template choice; A/B infrastructure | RL basics, experimentation |
| 4 · GIF | 9–10 | Clip library, caption timing, Modal worker | Async media pipelines |
| 5 · Video + voice | 11–13 | Script → TTS → assembly → subtitles | Multimodal pipelines, cost per output |
| 6 · SFT | 14–15 | Fine-tuned open model in shadow mode | Fine-tuning, distillation, LoRA |
| 7 · Reward model + DPO | 16–18 | Humour scorer; DPO model A/B-tested against Opus | Preference learning |
| 8 · GRPO | 19–21 | Online RL experiment + write-up | Policy gradients, reward hacking, KL penalty |
| 9 · Scale + case study | 22+ | Cost optimisation, monitoring, case study | LLMOps, portfolio |

## MVP scope (phases 0–1)

- **One input box:** "What do you want to say?", plus an optional brand profile (product, audience, tone, words to avoid).
- **About 30 hand-annotated templates.** The user picks templates, or the AI picks.
- **4 memes out.** The user can edit text inline, download, or regenerate.
- **Silent feedback capture:** picks, edits, downloads, shares, plus an optional 😂 / 😐 rating.
- **Stack:** Next.js on Vercel, Neon (Postgres + pgvector), Vercel Blob, Claude via the API.

## Success metrics

- Share-or-download rate per generation
- How much users edit captions (fewer edits = the AI got it right)
- Judge–human agreement on the golden set
- Cost and latency per output
