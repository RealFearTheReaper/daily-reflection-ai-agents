# Changelog

All notable changes to this repository are documented here. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/).

## [v1.2.0] - 2026-12-15

### Added
- `index.html`: Added the **Surviving Context Compaction: The Four-Layer Clean-Room Defense** section (`#compaction`) explaining *False Continuity*, presenting the 4-layer defense table (Cold-Start Gate, 5-Line Resume Pointers, Deterministic `PreCompact`/`SessionStart` Hooks & `post_compaction_drift` Audit, and 1-Click Clean-Room Handoff) with container-responsive mobile stacked cards, WCAG 1.4.13 `data-tip` tooltips, grayscale `@media print` styling, and links to `RealFearTheReaper/Shared_AI_Skills` (`v2.13.0`) and `RealFearTheReaper/Gemini-Full-Session-Exporter` (`v1.5.0`).
- `AGENT_HARNESS_BLUEPRINT.md`: Added Section 6 (`Compaction Resilience & Clean-Room Handoff Protocol`) documenting the 4 layers, 5-line `Resume Pointers` template, `[CLEAN-ROOM HANDOFF]` sentinel format, and `PreCompact`/`SessionStart` hook recipe.

### Changed
- `llms.txt`, `README.md`, and `index.html`: Bumped version badge to `v1.2.0` and updated discovery summaries for the Four-Layer Context Compaction Defense.

## [v1.1.0] - 2026-12-13

### Changed
- `index.html`: Replaced pitch-black `#000000` canvas with calm dark-slate OKLCH surfaces to eliminate text halation, compacted the hero above the fold with KPI cards and 1-click Copy Audit Prompt buttons, added a sticky jump-nav and 2px scroll-progress bar, converted the Five Laws section to TL;DR-first expandable cards paired with a Dual-Coding stat rail, made the 5-row benchmark SVG chart hover/keyboard interactive, added 1-tap severity filter pills to the Six Anti-Patterns table and a 10-second Tier Picker, added WCAG 2.2 SC 1.4.13 custom tooltips (zero native `title=` attributes), and added a full grayscale/black-toner `@media print` stylesheet.
- `README.md` & `llms.txt`: Rewrote opening copy under the Two-Layer Plain-English and Scope-Preservation standard (`<= 22` words/sentence average) and updated theme descriptions to match `v1.1.0`.

## [v1.0.3] - 2026-11-30

### Changed
- Renamed repository from `sleep-time-agent-harness` to `daily-reflection-ai-agents` and updated canonical GitHub Pages, Open Graph, `README.md`, and `llms.txt` URLs.

## [v1.0.2] - 2026-11-28

### Changed
- Clarified upfront across the hero lead, Open Graph/Twitter link preview descriptions, architecture diagram caption, `README.md`, and `AGENT_HARNESS_BLUEPRINT.md` that this pattern works with existing off-the-shelf AI assistants (no custom agents to build, no unattended overnight token loops) and reduces per-prompt context token burn.

## [v1.0.1] - 2026-11-28

### Changed
- Updated essay headline, HTML/Open Graph title metadata, `README.md`, and `llms.txt` to *Daily Reflection for Self-Improving AI Agents* for clearer readability across technical and non-technical audiences.

## [v1.0.0] - 2026-11-28

### Added
- `index.html`: Standalone true-black (`#000000`, WCAG AAA) architectural synthesis essay with embedded schematics, static SVG benchmark chart, and Open Graph metadata.
- `AGENT_HARNESS_BLUEPRINT.md`: Stack-agnostic, agent-digestible implementation specification (Phases 0-3, Four-Ring Progressive Disclosure mapping, `evolution_ledger.json` schema, and deterministic invariant checks).
- `llms.txt`, `assets/og-preview.png`, `.nojekyll`, `README.md`, MIT `LICENSE`, and `.gitignore` for standalone GitHub Pages hosting.
