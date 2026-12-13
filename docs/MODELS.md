# Models

For v1, the visuals are **assembled by code, not drawn by AI**. AI writes the jokes, scripts and timing; code puts them onto templates, clips and voice. That keeps output fast, cheap, consistent and on-brand.

Model versions and prices were checked on 2026-12-13. Non-Claude models change fast, so re-check them before building each phase.

## Text and vision (all formats)

| Job | Model | Price per 1M tokens (in / out) | Why |
|---|---|---|---|
| Write captions, carousel stories, video scripts | Claude Opus 5.5 | $4 / $20 | Humour needs the strongest model |
| Judge and rank (sees the rendered output) | Claude Sonnet 5.5 | $2 / $10 | A different model from the writer, which avoids self-preference |
| Understand the brief; safety filter | Claude Haiku 5.5 | $0.10 / $0.50 | Cheap and fast for narrow jobs |
| Annotate templates (once per template) | Claude Opus 5.5, with vision | one-off | Drafts each template's meaning, slots and tone for human review |
| Embeddings | Voyage AI, or open BGE / e5 | low | Claude doesn't make embeddings; vectors are stored in Neon pgvector |

Rough cost: **₹3–8 per set of 4 image memes.** If Sonnet 5.5 writes well enough on the eval set, the cost roughly halves.

## Per format

| | Image + text | Carousel | GIF | Short video + voice |
|---|---|---|---|---|
| Writes | Opus 5.5: captions | Opus 5.5: panel story | Opus 5.5: captions + timing | Opus 5.5: script, clip picks, on-screen text |
| Judges | Sonnet 5.5 (image) | Sonnet 5.5 | Sonnet 5.5 (key frames) | Sonnet 5.5 (script + key frames) |
| Safety | Haiku 5.5 | Haiku 5.5 | Haiku 5.5 | Haiku 5.5 |
| Visuals | Template library | Templates or brand images | Clip library (licensed or original) | Stock video (Pexels) + templates |
| Voice | — | — | — | ElevenLabs (Sarvam Bulbul for Indian languages) |
| Subtitles | — | — | — | ElevenLabs word timings (Whisper as backup) |
| Assembly | Satori / Sharp | Satori / Sharp | FFmpeg | Remotion + FFmpeg on Modal |

## Generative visual models: later, optional

| Use | Options | When |
|---|---|---|
| Original templates (avoids copyright) | Gemini image (Nano Banana), GPT Image, Flux (via fal or Replicate) | Phase 0, offline, human-approved |
| Carousel panel art in the brand's style | Same as above | After the MVP; premium |
| Animate a still template into a GIF | Kling, Runway, Veo (image-to-video) | After GIF v1 works with clips |
| Generated video scenes | Veo, Kling, Sora-class | Premium tier only (~₹20–100+ per clip, minutes to render) |

**Why code first:** memes work because the format is recognisable and the timing is exact. Generative models drift in style, garble text and cost 10–100× more.

## Training (the learning track)

| Rung | Model / tool |
|---|---|
| Base model | Open ~8B model (Qwen or Llama family, latest at build time) |
| SFT, DPO, reward model, GRPO | Unsloth + Hugging Face TRL |
| Reward model | Small open model (~1–3B) trained as a "which is funnier" scorer |
| Hosting | Together, Fireworks or Modal |
| Compute | Colab (VS Code extension) to learn, Modal for bigger runs |
