# Gleeman

**Content, marketing and sales skills for AI coding agents.** Named after the travelling storytellers of the Wheel of Time: just as the gleeman carry tales from town to town, these skills carry a brand's story to its audience.

[![License: MIT](https://img.shields.io/github/license/imagewize/gleeman?color=blue)](LICENSE.md)
[![Windfinder](https://img.shields.io/badge/split-from-windfinder-orange)](https://github.com/imagewize/windfinder)

This repository is the new home for the content, marketing and sales skills and agents split out of [windfinder](https://github.com/imagewize/windfinder) — see [imagewize/windfinder#210](https://github.com/imagewize/windfinder/issues/210). Windfinder keeps the WordPress theme-building toolbox; gleeman gets the skills that write, optimize and sell the content that ships on those themes.

> **Migration in progress.** The skills and agents move over from windfinder in a later step. Until then they install from windfinder as `windfinder:<name>`; after the move they become `gleeman:<name>` and the install instructions below apply.

## What will live here

- **Skills** — `ai-seo`, `cold-email`, `competitors`, `copywriting`, `cro`, `first-hand-proof`, `keyword-gap-analysis`, `linkedin-comment-queue`, `linkedin-content-planner`, `linkedin-post-writer`, `product-marketing`, `publish-hygiene`, `real-browser-control`, `schema`, `seo-audit`, `serp-check`, `upwork-proposal`
- **Agents** — `outreach-marketer`, `seo-content-writer`, `seo-publish-reviewer`

## Install (after the migration)

### Mistral Vibe

```toml
skill_paths = ["~/code/gleeman/skills"]
```

```bash
mkdir -p ~/.vibe/agents && rsync -a ~/code/gleeman/agents/ ~/.vibe/agents/
```

### Claude Code

```
/plugin install gleeman --marketplace imagewize/gleeman
```

## License

MIT — see [LICENSE.md](LICENSE.md).
