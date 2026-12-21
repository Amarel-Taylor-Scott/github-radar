---
name: github-radar
description: Pure-stdlib, metadata-only GitHub discovery and multi-catalog ranking engine for fast-moving repositories, cross-agent extensions (Claude, Codex, MCP, Gemini CLI, OpenCode), and 18 technical project domains with SHA-256 publication manifests.
---

# github-radar

Use this skill to run or inspect `github-radar`'s three zero-dependency, read-only discovery engines: (1) General GitHub Radar (`github-radar`), (2) Agent Extension Radar (`scripts/run_agent_extension_radar.py`), and (3) Multi-Domain Project Radar (`project-radar` across 18 technical catalogs).

## Safety and Supply-Chain Guarantees

- Pure Python 3.10+ standard library runtime: zero third-party runtime dependencies (`pyproject.toml`).
- Strictly metadata-only discovery: collectors query public metadata endpoints and never clone, import, install, build, or execute discovered repositories, skills, hooks, plugins, or MCP servers.
- Tamper-evident publication fences: every Project Radar publication emits `publication-manifest.json` containing byte sizes and SHA-256 digests and fails closed if any catalog collapses, schema drifts, or checksum mismatches.

## Deterministic CLI Workflows

```bash
# 1. Install offline into an isolated environment
python3 -m pip install --no-deps --no-build-isolation .

# 2. Run General GitHub Radar (Search API + Trending + cross-source corroboration)
python3 -m github_radar --top 20 --format json
python3 -m github_radar --out-dir /tmp/radar_out --format markdown,json,atom

# 3. Run Agent Extension Radar (Claude Skills, Tools, Plugins & cross-agent extensions)
python3 scripts/run_agent_extension_radar.py --config agent_extensions.json
python3 scripts/compact_agent_extension_outputs.py

# 4. Run 18-domain Project Radar (optional GITHUB_TOKEN raises GitHub API rate limits)
python3 scripts/project_radar.py --config project_radars.json

# 5. Execute the full offline stdlib test suite (80 unit tests)
python3 -m unittest discover -s tests
```

## Continuous `0-100` Analog Signal & Evidence-Confidence Calibration

`github-radar` avoids collapsing project evaluation into a single raw star count or binary trending flag. Instead, each catalog normalizes orthogonal `0-100` analog dimensions (`popularity`, `momentum`, `maintenance`, `metadata_quality`, `community_health`, `adoption_depth`, `relevance`, `novelty`, `under_recognition`) and weights growth velocity by continuous `0-100%` measurement confidence:

| Measurement State | Signal Confidence (`0-100`) | Epistemic Treatment in Momentum Scoring |
| --- | --- | --- |
| Provisional lifetime estimate (no prior radar snapshot) | `25.0` | Damped (`0.25x`) after catalog-local normalization; deltas remain `null` (never fabricated as `0`) |
| Partial rolling observation window (`1..6` days) | `25.0 - 99.9` | Monotonically increases as measured daily history accumulates |
| Verified 7-day rolling baseline | `100.0` | Full `1.00x` confidence weight on measured velocity, acceleration, and relative growth |

Inspect `review-queue.json` and `audit.json` alongside leaderboard scores to surface high-attention repositories with incomplete or contending evidence.

## Reference Files

- Overview, 18 catalogs, and methodology summary: [README.md](README.md)
- Detailed multi-domain scoring specification: [docs/PROJECT_RADARS.md](docs/PROJECT_RADARS.md)
- Agent Extension Radar specification: [docs/AGENT_EXTENSION_RADAR.md](docs/AGENT_EXTENSION_RADAR.md)
- LLM discovery manifest: [llms.txt](llms.txt)
- Prior art and originality notice: [ATTRIBUTION_AND_PRIOR_ART.md](ATTRIBUTION_AND_PRIOR_ART.md)
- License terms: [LICENSE](LICENSE)
