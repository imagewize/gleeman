# Vibe skills

Skills run inside your project with Vibe's tools and are invoked as slash commands. **Source** shows where a skill came from — imported skills keep their upstream `LICENSE` and record the pinned commit in `metadata.source`. The theme-building toolbox (design, block themes, code review, DevOps) lives in [windfinder](https://github.com/imagewize/windfinder); install both `skill_paths` to use them together.

## SEO, AI search & CRO

| Skill | What it does | Source |
|-------|--------------|--------|
| [`/seo-audit`](../skills/seo-audit/SKILL.md) | On-page/technical SEO audit: keywords, title, meta, headings, internal links, images, crawlability — run before publishing. | Imagewize |
| [`/ai-seo`](../skills/ai-seo/SKILL.md) | AEO/GEO/LLMO — optimize content for AI search engines (ChatGPT, Perplexity, Claude, Gemini) and zero-click answers. | coreyhaines31 |
| [`/serp-check`](../skills/serp-check/SKILL.md) | Pre-draft SERP analysis: who ranks on page 1, search intent, winnable angle, content brief. | Imagewize |
| [`/keyword-gap-analysis`](../skills/keyword-gap-analysis/SKILL.md) | Competitor keyword gaps scored by volume/difficulty/relevance, tied to your services. | Imagewize |
| [`/schema`](../skills/schema/SKILL.md) | JSON-LD structured data for WordPress — FAQPage, Article, Service, Organization, BreadcrumbList — with validation rules. | coreyhaines31 |
| [`/cro`](../skills/cro/SKILL.md) | Conversion rate audit: above-the-fold, CTAs, forms, trust signals, performance — prioritized fix list. | coreyhaines31 |

## Content & copy

| Skill | What it does | Source |
|-------|--------------|--------|
| [`/copywriting`](../skills/copywriting/SKILL.md) | PAS+AIDA marketing copy for any page — headlines, heroes, CTAs, value propositions. | coreyhaines31 |
| [`/first-hand-proof`](../skills/first-hand-proof/SKILL.md) | Inject original tests, data, decisions and stories into content so competitors can't copy it. | Imagewize |
| [`/competitors`](../skills/competitors/SKILL.md) | Competitor comparison pages: "X alternative", "X vs Y", battle cards — four formats. | coreyhaines31 |
| [`/landing-page`](../skills/landing-page/SKILL.md) | High-converting landing pages — structure, layouts, conversion strategy, copy templates, SEO/AEO — with a block-pattern handoff (output converts to WordPress block patterns with windfinder's `html-to-block-theme`). | MengTo |
| [`/product-marketing`](../skills/product-marketing/SKILL.md) | Product marketing context document (`.agents/product-marketing.md`) that other marketing skills reference. | coreyhaines31 |

## Outreach & sales

| Skill | What it does | Source |
|-------|--------------|--------|
| [`/cold-email`](../skills/cold-email/SKILL.md) | B2B cold email sequences — subject lines, hooks, multi-touch follow-ups, personalization. | coreyhaines31 |
| [`/upwork-proposal`](../skills/upwork-proposal/SKILL.md) | Qualify an Upwork job, research the client's site, draft a proposal whose first 200 characters survive the applicant list, decide the boost, submit and log it. | Imagewize |
| [`/linkedin-comment-queue`](../skills/linkedin-comment-queue/SKILL.md) | Manual LinkedIn soft-funnel: find posts to comment on, draft comments, decide follow/connect. | Imagewize |
| [`/linkedin-content-planner`](../skills/linkedin-content-planner/SKILL.md) | Weekly LinkedIn plan: 2-5 posts from pillar mix + hook formulas + posting windows, a recycling slot for proven posts, daily comment targets. Manual only. | sergebulaev |
| [`/linkedin-post-writer`](../skills/linkedin-post-writer/SKILL.md) | Draft or repurpose one LinkedIn post: goal-picked hook formula, 2026 feed heuristics, AI-tell scrub, alt text, approval card. Manual only. | sergebulaev |
| [`/wp-site-recon`](../skills/wp-site-recon/SKILL.md) | Read-only recon of an existing WordPress site from its public URL — domain/hosting, theme and plugin stack, theme upkeep, URL history, page snapshot — before quoting a rebuild or takeover. | Imagewize |

## Publishing hygiene & browser tooling

| Skill | What it does | Source |
|-------|--------------|--------|
| [`/publish-hygiene`](../skills/publish-hygiene/SKILL.md) | Pre-publish hygiene: strip invisible Unicode from drafts, check images for C2PA/AI/EXIF metadata. | guillaumemeyer |
| [`/real-browser-control`](../skills/real-browser-control/SKILL.md) | Drive the user's real logged-in Chrome via Real Browser MCP (extension + local MCP over localhost WebSocket, no CDP port): verify in the browser that is already past SSO, read open tabs, use existing sessions. Read-only first on authenticated dashboards. | ofershap |

## Content workflow

The SEO and content skills form a pipeline for blog posts, landing pages and outreach:

```
product-marketing → keyword-gap-analysis / serp-check → first-hand-proof → draft
  → seo-audit + schema + ai-seo → publish-hygiene → publish
  → cro (on the landing page) / cold-email + linkedin-comment-queue (outreach)
  → linkedin-content-planner + linkedin-post-writer (LinkedIn content: weekly plan, drafts, recycling)
```

Three agents split the pipeline: [`seo-content-writer`](../agents/seo-content-writer.toml) (research and drafting), [`seo-publish-reviewer`](../agents/seo-publish-reviewer.toml) (pre-publish gate) and [`outreach-marketer`](../agents/outreach-marketer.toml) (cold email and LinkedIn). See [agents.md](agents.md).

## `/real-browser-control` usage

Drives the user's real, logged-in Chrome through [real-browser-mcp](https://github.com/ofershap/real-browser-mcp) (MIT): local MCP server + MV3 extension over a localhost WebSocket — useful for read-only Search Console reads, verifying a live page past SSO, reading LinkedIn under Vibe. Needs more than `skill_paths`: the extension loaded in Chrome and a `[[mcp_servers]]` stdio entry in `~/.vibe/config.toml`. Recommended install is from the pinned source (clone, `git checkout 173c964c3df3ea247a7b65ef519f664771709f12`, `npm install && npm run build`, load `extension/` unpacked at `chrome://extensions`), not the thin-reviewed store listing. Setup, tool table, guardrails: [skills/real-browser-control/SKILL.md](../skills/real-browser-control/SKILL.md). `scripts/real-browser-driver.mjs` is a direct stdio driver for sessions where the MCP server is not registered.

```
/real-browser-control                    # load the skill, then drive the real browser via browser_* tools
```

Full setup steps: [docs/install.md](install.md#real-browser-access).
