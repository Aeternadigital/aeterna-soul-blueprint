# CLAUDE.md

This file is shared memory for any Claude Code session working in this repo —
desktop, CLI, or web/mobile. Read it first so context carries across devices.

## What this project is

**Aeterna Digital Soul Engine** — a *concept / manifesto* project by Thomas Zhang,
not a software codebase. It explores how to preserve and continue a person's
cognition, personality, and communication style in digital form.

Core idea (the "Soul as a Burning State" architecture):

- **Mamba — Affective Hub.** A persistent hidden state, always running. Does not
  load memory at runtime. Decides what to handle itself vs. route out.
- **LLM — Rational Coprocessor.** Called on demand for purely rational problems,
  returns the result to Mamba.
- **Memory — Background Tinting.** Never loaded at runtime; used offline during
  "sleep" to re-align the hidden state so the soul stays itself over time.

## Repository layout

- `README.md` / `README.zh-CN.md` — bilingual main manifesto (the architecture).
- `docs/original-concept-2026-03-09.md` — earliest version (product-whitepaper angle:
  compressing a general AI into a specific person via a layered filter framework).
- `docs/origin-conversation-2026-05-12.md` — origin conversation (Thomas Zhang ×
  Gemini, 2026-05-12) that the Mamba architecture emerged from. Historical record.
- `LICENSE`

The March concept and the May concept are *complements, not replacements*:
March = how to compress a person; May = how to keep that person continuously alive.

## Working notes

- This is an idea looking for builders, not a product. There is no code, no build,
  no tests. Treat docs as the primary artifact.
- The project is bilingual (EN + 中文). The author (Thomas) communicates in Chinese.
- When editing prose, preserve substance; keep the existing voice.
