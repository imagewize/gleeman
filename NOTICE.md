# NOTICE

This repository is MIT licensed (see `LICENSE.md`). It curates and adapts skills, agents
and plugins from third-party open-source sources; the ones here moved from
[windfinder](https://github.com/imagewize/windfinder) at the split
([imagewize/windfinder#210](https://github.com/imagewize/windfinder/issues/210)). The
import policy is in `docs/external-skills-sourcing-plan.md` (section 2); the verified
source register with licenses and pinned commits is `docs/sources.md`.

Rules:

- Only MIT, Apache-2.0, CC0-1.0, BSD-2/3-Clause, Unlicense or public-domain sources are
  imported. NonCommercial, ShareAlike, GPL, no-license and proprietary-derivative sources
  are reference-only and are never copied.
- MIT and Apache-2.0 require retaining the upstream copyright notice: when a source ships
  a per-skill LICENSE, it is copied into the imported artifact's directory; otherwise the
  upstream LICENSE is linked from the artifact's `metadata.source` and from `docs/sources.md`.
- Every imported artifact records its origin in `metadata.source` and gets a row in the
  import log in `docs/sources.md`.

## Third-party material currently included

- `skills/landing-page/` — from `github.com/MengTo/Skills`, MIT (© 2026 Meng To, see the
  copied `LICENSE`), pinned `ef5f85130d083d33e08cb19f6ee23cdde2d406ab`
- `skills/ai-seo/`, `skills/cold-email/`, `skills/competitors/`, `skills/copywriting/`
  and `skills/cro/` — full upstream (SKILL.md, `references/`, `evals/`; only the frontmatter
  adapted) from `github.com/coreyhaines31/marketingskills`, MIT; `skills/schema/` and
  `skills/product-marketing/` — adapted and condensed from the same repository, MIT (© 2025 Corey Haines, see the copied
  `LICENSE` in each), upstream commit `88c79f6528a9347420e57ceb1fff9a60de651768` recorded at 2026-11-05; the
  skills were first imported from an earlier revision in May 2026
- `skills/publish-hygiene/` — adapted from `skills/clean-user-facing-text` in
  `github.com/guillaumemeyer/watermarks-remover`, MIT (© 2026 Guillaume Meyer and
  contributors, see the copied `LICENSE`), upstream commit `5a62be6338d2812372b1da440e55c82922f97d53`; the
  rewrite, stylometry and detector scripts were removed
- `skills/serp-check/` is original; its method borrows from the `serp-analysis` skill in
  `github.com/aaron-he-zhu/aaron-marketing-skills`, Apache-2.0, upstream commit `a285188d99663e2825dc79832ba898ca890f39a1`.
  No text or code was copied
- `skills/real-browser-control/` — from `github.com/ofershap/real-browser-mcp`
  (skill adapted; server + extension are installed from upstream, not copied), MIT
  (© 2026 Ofer Shapira, see the copied `LICENSE`), pinned
  `173c964c3df3ea247a7b65ef519f664771709f12`
- `skills/linkedin-content-planner/` and `skills/linkedin-post-writer/` — from
  `github.com/sergebulaev/linkedin-skills`, MIT (© 2026 Sergey Bulaev, see the copied
  `LICENSE` in each), pinned `8f8bc4b40a2d5419b2dcf898772b85712cfbdf41`; ported and
  condensed, publishing/scraping backends removed (manual-only)

Full register with all approved sources: `docs/sources.md`. Entries are added here as
imports land.
