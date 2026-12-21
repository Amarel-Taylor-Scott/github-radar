# Attribution, Prior Art, and Originality Notice

This repository contains **original, clean-room Python standard library implementations** released under the MIT License ([LICENSE](LICENSE)). No third-party source code is copied or vendored into `github_radar/` or `scripts/`. Published catalogs in `feeds/` and `docs/` index public repository metadata and link directly to each upstream author's repository without executing external code.

| Concept Used | Foundational Author(s) / Standard | Reference | Our Implementation |
| --- | --- | --- | --- |
| Inverse Document Frequency (Catalog-Local Novelty) | K. Sparck Jones (1972) | *A statistical interpretation of term specificity and its application in retrieval* (*Journal of Documentation*) | Deterministic catalog-local IDF scoring over repository names, descriptions, and topics in Project Radar. |
| Log-Scaled Popularity & Exponential Recency Decay | Classic bibliometric & information-retrieval ranking | `log10` adoption scaling paired with exponential push-age decay and confidence-weighted growth | Multi-dimensional scoring in `github_radar/ranking.py` and `github_radar/project_scoring.py`. |
| Atom 1.0 Syndication Feeds | M. Nottingham, R. Sayre | IETF RFC 4287 (The Atom Syndication Format) | Pure-stdlib Atom feed generation and XML parse validation (`projects.atom` and general `--format atom`). |
| Tamper-Evident Publication Manifests | NIST | FIPS 180-4 (SHA-256) | Byte-size and SHA-256 digest verification across all emitted publication artifacts (`publication-manifest.json`). |
| Public Metadata & Extension Schemas | GitHub REST API; MCP & Agent Skills specifications | Public GitHub Search/Community APIs; `SKILL.md` & MCP manifest conventions | Read-only metadata inspection and provenance recording in `github_radar/` and `scripts/agent_extension_radar.py`. |

Please report any missing attribution or license notice issue via the repository issue tracker.
