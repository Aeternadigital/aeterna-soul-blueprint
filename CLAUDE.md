# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is a **documentation-only repository** — there is no code, build system, package manager, linter, or test suite. It publishes a conceptual blueprint ("Soul as a Burning State") for a three-component digital-soul architecture, released under CC0 by Thomas Zhang. It is explicitly framed as "an idea looking for builders," not a software project.

The architecture described (do not confuse it with implemented code):

- **Mamba — Affective Hub**: an always-on persistent hidden state that routes incoming signals; it never loads memory at runtime.
- **LLM — Rational Coprocessor**: invoked on demand by Mamba for purely rational tasks, then returns results to Mamba.
- **Memory — Background Tinting**: never loaded at runtime; used only for offline re-alignment of the hidden state during "sleep."

## Repository structure

- `README.md` — the main blueprint (English), May 2026 iteration of the idea.
- `README.zh-CN.md` — the Chinese counterpart of the README. **These two files are a bilingual pair: any substantive change to one must be mirrored in the other.** The Chinese version is not a literal translation; it carries the same structure and meaning in natural Chinese prose.
- `docs/original-concept-2026-03-09.md` — the earlier March 2026 filter-based concept (personality compression, relationship tiers, passive capture). A historical record, deliberately preserved alongside — not superseded by — the May architecture.
- `docs/origin-conversation-2026-05-12.md` — the lightly edited transcript of the Thomas Zhang / Gemini conversation that produced the May architecture. Mostly in Chinese.
- `LICENSE` — CC0 1.0 Universal.

## Conventions

- **Historical documents are frozen.** The files in `docs/` are dated records; do not rewrite their substance. The origin conversation permits only light formatting fixes (its header documents the editing policy: UI artifacts removed, math notation reflowed, "substance unchanged").
- **Preserve the authorial voice.** The READMEs are written in first person by the author, with short declarative sentences and a manifesto-like tone ("Take it. Build it. Break it."). Edits should match this register, not flatten it into neutral technical prose.
- **Keep the two concepts distinct.** The March 2026 concept asks *how to compress a general AI into a specific person*; the May 2026 concept asks *how to keep that person continuously alive*. Documentation changes should maintain this framing rather than merging them.
- Cross-links between the READMEs and `docs/` files use relative paths; keep them working if files are renamed or added.
