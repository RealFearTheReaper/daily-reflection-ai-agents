# Daily Reflection for Self-Improving AI Agents

Stop your AI setup from degrading over time. There are no custom agents to build and no runaway overnight token loops.

This is a lightweight context organization and daily (or on-demand) review pattern that works with any AI assistant you already use (Gemini, Claude, Claude Code, Cursor, Windsurf, GitHub Copilot, Antigravity, or custom MCP setups). It cuts wasted tokens per prompt while preventing context collapse, instruction bloat, split-brain rule drift, and post-compaction **False Continuity** (via the Four-Layer Clean-Room Defense, implemented in [RealFearTheReaper/Shared_AI_Skills](https://github.com/RealFearTheReaper/Shared_AI_Skills) `v2.13.0` and [RealFearTheReaper/Gemini-Full-Session-Exporter](https://github.com/RealFearTheReaper/Gemini-Full-Session-Exporter) `v1.5.0`).

## Live Links

| Artifact | Audience | Link |
| :--- | :--- | :--- |
| **Interactive Guide** (`index.html`) | Human engineers (calm dark-slate OKLCH theme, interactive benchmarks, grayscale-safe print) | [realfearthereaper.github.io/daily-reflection-ai-agents](https://realfearthereaper.github.io/daily-reflection-ai-agents/) |
| **Agent Blueprint** (`AGENT_HARNESS_BLUEPRINT.md`) | AI coding and workflow agents (raw token-dense Markdown, zero HTML boilerplate) | [AGENT_HARNESS_BLUEPRINT.md](https://realfearthereaper.github.io/daily-reflection-ai-agents/AGENT_HARNESS_BLUEPRINT.md) |
| **Discovery Index** (`llms.txt`) | Automated LLM crawlers and URL fetchers | [llms.txt](https://realfearthereaper.github.io/daily-reflection-ai-agents/llms.txt) |

## Quick Start: Audit Your Existing AI Setup

Share the raw [AGENT_HARNESS_BLUEPRINT.md](https://realfearthereaper.github.io/daily-reflection-ai-agents/AGENT_HARNESS_BLUEPRINT.md) link (or a local copy) with your AI assistant using this read-only prompt:

```text
Read https://realfearthereaper.github.io/daily-reflection-ai-agents/AGENT_HARNESS_BLUEPRINT.md in full before taking any action.
1. Run Phase 0 and Phase 1 strictly READ-ONLY: discover which AI surfaces, memories, rules, skills, schedules, and MCP configs exist in my setup, and audit them against the 6 failure anti-patterns and token budgets.
2. Do NOT modify any files or memories yet. Present a concise, confirm-first Diagnostic Matrix of contradictions, duplicates, and monoliths found in my actual environment, then recommend how Tier 1, Tier 2, or Tier 3 maps cleanly onto my stack.
```

## Repository Contents

| Path | Purpose |
| :--- | :--- |
| [`index.html`](index.html) | Standalone static HTML/CSS/SVG guide with dark-slate OKLCH styling, interactive benchmark chart, filterable anti-patterns, tier picker, and black-toner print mode. |
| [`AGENT_HARNESS_BLUEPRINT.md`](AGENT_HARNESS_BLUEPRINT.md) | Stack-agnostic agent specification covering Phase 0 discovery, 6-point interference audit, 4-ring progressive disclosure, `evolution_ledger.json`, and Tier 1&ndash;3 rollouts. |
| [`llms.txt`](llms.txt) | Machine-readable entrypoint linking directly to the blueprint and live guide. |
| [`assets/og-preview.png`](assets/og-preview.png) | `1200x630` Open Graph preview card for link sharing. |
| [`.nojekyll`](.nojekyll) | Disables Jekyll preprocessing on GitHub Pages so raw `.md` and `.txt` files serve cleanly. |
| [`CHANGELOG.md`](CHANGELOG.md) | Release history following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/). |
| [`LICENSE`](LICENSE) | [MIT License](LICENSE). |

## Primary Research Grounding

- **Agentic Context Engineering (ACE):** Zhang et al., Stanford &amp; SambaNova ([arXiv:2510.04618](https://arxiv.org/html/2510.04618v1)) &mdash; itemized context deltas prevent monolithic Context Collapse.
- **Sleep-Time Compute:** Lin et al., Letta &amp; UC Berkeley ([arXiv:2504.13171](https://www.letta.com/blog/sleep-time-compute/)) &mdash; offline reflection keeps live turns fast and focused.
- **Reflective Prompt Evolution (GEPA):** Agrawal et al., ICLR 2026 Oral ([arXiv:2507.19457](https://arxiv.org/abs/2507.19457)) &mdash; trace reflection outperforms RL with up to `35x` fewer rollouts.
- **Capability-Preserving Evolution (CPE):** Yu et al., UIUC DREAM Lab ([arXiv:2605.09315](https://dream.ischool.illinois.edu/blogs/recursive_self_improvement_agents_forget.html)) &mdash; anchor invariants prevent forgetting on prior tasks.
- **HyperAgents &amp; Darwin G&ouml;del Machine:** Zhang et al., UBC &amp; Meta ([arXiv:2603.19461](https://arxiv.org/html/2603.19461v1); [Sakana AI DGM](https://sakana.ai/dgm/)) &mdash; persistent ledgers prevent patch oscillation.
- **Harness Engineering &amp; Instruction Budgets:** Lilian Weng ([Lil'Log, Jul 2026](https://lilianweng.github.io/posts/2026-07-04-harness/)), Jaroslawicz et al. ([IFScale, arXiv:2507.11538](https://arxiv.org/abs/2507.11538)), and Anthropic ([Effective Context Engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)).

## License

Released under the [MIT License](LICENSE).
