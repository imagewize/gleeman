# Sources — external material register

Register of external sources curated into this repo (skills, agents, connector
recommendations), split from [windfinder](https://github.com/imagewize/windfinder) — see
[imagewize/windfinder#210](https://github.com/imagewize/windfinder/issues/210). Import
policy: `docs/external-skills-sourcing-plan.md` section 2 — only MIT, Apache-2.0, CC0-1.0,
BSD-2/3-Clause, Unlicense or public domain may be imported. Windfinder's full register
(WordPress, design, DevOps sources) stays in its
[sources.md](https://github.com/imagewize/windfinder/blob/main/docs/sources.md).

- Every import gets a row in the **Import log** below, with the pinned commit hash.
- Licenses were verified on **2026-11-02** (windfinder) / re-verified at the pinned commits
  listed; pinned commits via `git ls-remote`. Re-check both on every sync — upstream
  licenses and content change.
- Repo-level license is only a gate: index repos mix licenses per artifact, so each
  artifact gets its own license check before import (quality gate 0 in the plan).

## Source register

### Ready to import (permissive license verified)

| Source | License | Verified by | Pinned commit | Area |
|---|---|---|---|---|
| `coreyhaines31/marketingskills` | MIT | LICENSE fetched at pinned commit, 2026-11-05 | `88c79f6528a9347420e57ceb1fff9a60de651768` (main) | marketing, SEO, CRO, copywriting |
| `MengTo/Skills` | MIT | LICENSE fetched | `ef5f85130d083d33e08cb19f6ee23cdde2d406ab` (main) | web design (landing-page) |
| `guillaumemeyer/watermarks-remover` | MIT | LICENSE fetched at pinned commit, 2026-11-05 | `5a62be6338d2812372b1da440e55c82922f97d53` (main) | invisible Unicode / AI-mark handling |
| `aaron-he-zhu/aaron-marketing-skills` | Apache-2.0 | LICENSE fetched at pinned commit, 2026-11-05 | `a285188d99663e2825dc79832ba898ca890f39a1` (main) | reference only: serp-analysis method |
| `ofershap/real-browser-mcp` | MIT | LICENSE fetched at pinned commit + GitHub API, 2026-11-09 | `173c964c3df3ea247a7b65ef519f664771709f12` (main) | real-browser agent-control skill (MCP server + Chrome extension). Fallback if it is deleted: the fork `imagewize/real-browser-mcp` |
| `sergebulaev/linkedin-skills` | MIT | LICENSE fetched at pinned commit + GitHub API, 2026-11-16 | `8f8bc4b40a2d5419b2dcf898772b85712cfbdf41` (main) | LinkedIn content planning, post writing, repurposing, hook formulas |

### Reference-only (never import)

| Source | License | Why |
|---|---|---|
| `anubhav-vibe` (anubhavg-icpl/vibe) | CC BY-NC-SA 4.0 | NonCommercial + ShareLike conflict with this repo's MIT; ideas only |
| `jiji262/claude-design-skill` | — | adapted from Anthropic's internal design prompt; derivative of proprietary material — never import |

See [windfinder's sources.md](https://github.com/imagewize/windfinder/blob/main/docs/sources.md)
for the full reference-only list (WordPress org repos without licenses, GPL sources, etc.)
— the same rules apply here.

## Import log

One row per imported artifact; the artifact's `metadata.source` must match the row.
Rows moved from windfinder at the split (2026-12-29).

| Date | Artifact (destination) | Source repo + path | License | Pinned commit | metadata.version |
|---|---|---|---|---|---|
| 2026-11-02 | `skills/landing-page/` (SKILL.md + REFERENCES.md + LICENSE) | `github.com/MengTo/Skills` agent-skills/web-design/landing-page | MIT | `ef5f85130d083d33e08cb19f6ee23cdde2d406ab` | 1.0.0 |
| 2026-11-05 | `skills/ai-seo/`, `skills/cold-email/`, `skills/competitors/`, `skills/copywriting/`, `skills/cro/`, `skills/schema/`, `skills/product-marketing/` (SKILL.md + LICENSE each; adapted and condensed) | `github.com/coreyhaines31/marketingskills` skills/<same name> (first imported May 2026 from an earlier revision; commit is upstream HEAD at 2026-11-05) | MIT | `88c79f6528a9347420e57ceb1fff9a60de651768` | 1.0.0 (`schema`, `product-marketing` 1.0.1) |
| 2026-12-01 | `skills/ai-seo/`, `skills/cold-email/`, `skills/competitors/`, `skills/copywriting/`, `skills/cro/` (SKILL.md + references/ + evals/ + LICENSE each; full upstream, frontmatter adapted, replaces the condensed copies) | `github.com/coreyhaines31/marketingskills` skills/<same name> | MIT | `88c79f6528a9347420e57ceb1fff9a60de651768` | `ai-seo` 2.12.0, `cold-email` 2.2.1, `competitors` 2.3.0, `copywriting` 2.3.2, `cro` 2.0.3 |
| 2026-11-05 | `skills/publish-hygiene/` (SKILL.md + LICENSE; rewrite and scripts removed) | `github.com/guillaumemeyer/watermarks-remover` skills/clean-user-facing-text | MIT | `5a62be6338d2812372b1da440e55c82922f97d53` | 1.0.1 |
| 2026-11-05 | `skills/serp-check/` (original; method reference only, nothing copied) | `github.com/aaron-he-zhu/aaron-marketing-skills` serp-analysis | Apache-2.0 | `a285188d99663e2825dc79832ba898ca890f39a1` | 1.0.0 |
| 2026-11-09 | `skills/real-browser-control/` (SKILL.md adapted + LICENSE) | `github.com/ofershap/real-browser-mcp` skills/real-browser-control | MIT | `173c964c3df3ea247a7b65ef519f664771709f12` | 1.0.0 |
| 2026-11-16 | `skills/linkedin-content-planner/` (SKILL.md + references/ + LICENSE) | `github.com/sergebulaev/linkedin-skills` skills/linkedin-content-planner (ported, condensed; Publora/Apify backends dropped — manual only) | MIT | `8f8bc4b40a2d5419b2dcf898772b85712cfbdf41` | 1.0.0 |
| 2026-11-16 | `skills/linkedin-post-writer/` (SKILL.md + references/ + LICENSE) | `github.com/sergebulaev/linkedin-skills` skills/linkedin-post-writer + skills/linkedin-repurposer + references/hook-formulas.md, algorithm-heuristics.md, voice-rules.md (ported, condensed; manual only) | MIT | `8f8bc4b40a2d5419b2dcf898772b85712cfbdf41` | 1.0.0 |

Original skills (no import row needed; provenance in `metadata.source`): `seo-audit`,
`serp-check`, `keyword-gap-analysis`, `first-hand-proof`, `upwork-proposal`,
`linkedin-comment-queue` — authored by Imagewize, split from windfinder 2026-12-29.
