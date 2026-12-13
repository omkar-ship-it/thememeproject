# The Meme Project

People and brands describe what they want to say, optionally pick a meme template, and get back funny, resonant memes. For brands, the point is to **explain a complex message or product with one simple meme**.

It's also a hands-on lab for learning how AI products really work: the generation pipeline, evaluation, fine-tuning, and reinforcement learning from human preferences.

> **Status:** design stage. Nothing is built yet.

## Output formats

1. **Image + text**: a classic template meme, plus text-only formats ("Nobody: / Me:", "POV:", tweet-style)
2. **Carousel**: a 3–5 panel story, the main format for explaining products
3. **GIF**: a clip with captions timed to the reaction
4. **Short video with voice**: a 10–30 s script with voice, clips and subtitles

## The core idea

Don't generate meme images. Generate **the joke**.

A template is a fixed joke structure, for example "reject X, prefer Y". AI matches the message to the right structure and writes the captions; code renders them. That makes humour something we can measure and improve.

## Docs

- [Architecture](docs/ARCHITECTURE.md): the system, its components, data model, and failure modes
- [Models](docs/MODELS.md): which AI models do what, per format
- [Decisions](docs/DECISIONS.md): trade-offs made so far and questions still open
- [Roadmap](docs/ROADMAP.md): phases and what each one teaches
