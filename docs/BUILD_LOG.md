# Agentic Design Engineering Build Log

Chronicle of shipped changes. Newest entries first.

> Backfilled 3 Dec 2026 by Claude from git history, merged pull requests and [CHANGELOG.md](../CHANGELOG.md). Lines marked *(inferred)* are reconstructions, not records. Decisions: [DECISIONS.md](DECISIONS.md) · Roadmap: [ROADMAP.md](ROADMAP.md) · Release notes: [CHANGELOG.md](../CHANGELOG.md)

## 2026-11-12 — 0.4.0 "A Review, Not a Score" merged to main

- The /200 score and the 40/50 gates are replaced by a written review (findings, two judgements that never offset, a status). New shared reference `skills/shared/review.md` and new `/ade:review`; `/ade:audit` stays as an alias for 0.4.x (e4a20d6).
- Auditors look at renders at 1440 and 390 px before reading code (e4a20d6).
- Concept kinds beyond a place: place, instrument, material, grammar, data, type, quiet; the Fidelity Ladder reworded for every kind (be26bae).
- Registries, vocabulary, invariants and manifests bumped to 0.4.0 (16093d5); fixes from review before merge (2ae15db).
- Merged as PR #2 (release/0.4.0, 133f7bf).

## 2026-11-10 to 2026-11-12 — 0.3.4 and 0.3.5: techniques are a menu; /ade:direct

- 0.3.4 "The Addendum Lands": new `skills/shared/technique-neutrality.md`; style and move auditors stop failing restrained work; easter egg becomes conditional; golden-ratio split removed (ec78e6a).
- 0.3.5 "Taste First": new `/ade:direct` writes `ade_docs/direction.md` before any framework runs (3dd7dd9).
- Changelog for 0.3.4 cleaned of a pointer to private notes (4b54c16). Merged as PR #1 (release/0.3.5, c7eba4a).

## 2026-08-04 to 2026-08-06 — README rewritten for human and agent readers

- README refreshed for dual human and agent readers (87683d1), then rewritten in the author's own voice (f829dde).

## 2026-07-13 — 0.3.3 "The Agent-Native Repo"

- Root `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` and `CONCEPTS.md` added; new `/ade:setup` readiness check (3290dc5).
- Installation docs modernised: direct GitHub installs for Codex and Copilot (8a5df5d).

## 2026-07-05 — 0.3.2 "Sound, Fidelity, Evidence"

- Acoustic layer (opt-in earcons), the Metaphor Fidelity Ladder, audit against declared intent, and the evidence trail in `ade_docs/evidence/` (65b6d92).

## 2026-04-01 — 0.3.1 "Unlock the Creative Ceiling"

- Technology-agnostic rendering, Transformability replaces Buildability in metaphor scoring, Structural Feedback Loop from Style back to Build (b9156d4).
- Research-checked corrections on the GSAP licence note, P5.js and PixiJS scope, Theatre.js and WebGPU (69dcf8e). Merged from a Claude branch (0aea704).

## 2026-03-31 — 0.3.0: frameworks renamed to build, style, move, write, audit, compound

- Commands renamed from clear/place/alive/voice/transform to build/style/move/write/compound (abb9341).
- Pre-launch fixes to log naming, audit handoff and docs examples (abb6c09); Step 0 renamed from Comprehend to Understand (b7d2ce3).
- Demo video link and thumbnail added to the README (efbf753, 4386bf8, 8882047).

## 2026-03-30 — 0.2.0 architecture upgrade and Cursor support

- Plugin architecture upgrade, 20 changes from a critical review: Step 0 Product Portrait, autonomous mode, before and after scoring, a Write auditor, error recovery and structured handoffs (c66f337).
- Cursor plugin, Cursor marketplace manifest and rules (6c67ba6); READMEs updated for v2.0 (8b711f5); installation docs and Codex setup flow improved (dde745a); Mermaid chart styling (712ae1f).

## 2026-03-29 — 0.1.0 first release

- First commit of the plugin (bc88536), a full README with framework details and diagrams (4d94d24), `marketplace.json` for Claude Code installs (a1ea9e8), and an OpenAI Codex plugin with the MIT licence (4b8358f).
