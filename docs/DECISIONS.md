# Agentic Design Engineering Decisions

Decisions that shape the plugin, newest first. Backfilled 3 Dec 2026 by Claude from git history, merged pull requests and [CHANGELOG.md](../CHANGELOG.md).

- **2026-11-12** · A written review replaces the /200 score and the 40/50 gates; the gate is "no open blocker". `/ade:audit` stays as an alias for 0.4.x and is removed in 0.5.0 · PR #2, CHANGELOG v4.0
- **2026-11-12** · Auditors look at renders (1440 and 390 px) before reading code; with no capture a review is `source-inspected only` and cannot return Ready · PR #2 (e4a20d6)
- **2026-11-12** · Concepts are not only places: seven kinds (place, instrument, material, grammar, data, type, quiet); metaphor discovery runs only for a place · PR #2 (be26bae)
- **2026-11-12** · A direction check not held blocks only the framework that owns it, and the final review · PR #2 (2ae15db)
- **2026-11-10** · `/ade:direct` comes first: no framework replaces the owner's direction with one of its own · PR #1, CHANGELOG v3.5
- **2026-11-10** · Effects are techniques, not requirements: work is judged against its declared concept; the easter egg becomes conditional (a deliberate change of an invariant); golden-ratio split removed · PR #1, CHANGELOG v3.4
- **2026-07-13** · The source repo is agent-native: root `AGENTS.md` holds the two-package parity rule and the four-manifest versioning rule; `CONCEPTS.md` holds shared vocabulary · 3290dc5
- **2026-07-13** · Install straight from GitHub on every host; the clone and `install-codex.sh` flow is for contributors only · 8a5df5d
- **2026-07-05** · Sound is opt-in, off by default, never the only feedback channel · 65b6d92
- **2026-07-05** · Every Style transformation targets Metaphor Fidelity Ladder level 3 or above · 65b6d92
- **2026-04-01** · Rendering is technology-agnostic; metaphors that need structural change score higher (Transformability replaces Buildability) · b9156d4
- **2026-03-31** · Simple sequential verbs: build, style, move, write, audit, compound · abb9341
- **2026-03-30** · Every skill starts with Step 0, a Product Portrait of the codebase; gate failures get a two-retry cap with fallbacks · c66f337
- **2026-03-29** · Ship as a plugin for Claude Code and Codex under the MIT licence · a1ea9e8, 4b8358f
