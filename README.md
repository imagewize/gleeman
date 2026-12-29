# Gleeman

**Content, marketing and sales skills for AI coding agents.** Named after the travelling storytellers of the Wheel of Time: just as the gleeman carry tales from town to town, these skills carry a brand's story to its audience.

[![Latest release](https://img.shields.io/github/v/release/imagewize/gleeman?label=release&color=orange)](https://github.com/imagewize/gleeman/releases/latest)
[![License: MIT](https://img.shields.io/github/license/imagewize/gleeman?color=blue)](LICENSE.md)
[![GitHub stars](https://img.shields.io/github/stars/imagewize/gleeman?style=flat&color=yellow)](https://github.com/imagewize/gleeman/stargazers)
[![Mistral Vibe](https://img.shields.io/badge/Mistral-Vibe-FA520F)](https://docs.mistral.ai/vibe/)
[![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-D97757)](#claude-code)
[![Skills](https://img.shields.io/badge/skills-18-brightgreen)](docs/skills.md)
[![Agents](https://img.shields.io/badge/agents-3-brightgreen)](docs/agents.md)
[![Windfinder](https://img.shields.io/badge/split-from-windfinder-orange)](https://github.com/imagewize/windfinder)

[Quick start](#quick-start) · [Skills](docs/skills.md) · [Agents](docs/agents.md) · [Install](docs/install.md) · [Changelog](CHANGELOG.md)

---

This repository is the home of the content, marketing and sales skills and agents split out of [windfinder](https://github.com/imagewize/windfinder) — see [imagewize/windfinder#210](https://github.com/imagewize/windfinder/issues/210). Windfinder keeps the WordPress theme-building toolbox; gleeman gets the skills that write, optimize and sell the content that ships on those themes. Install both and the two halves compose: `landing-page` output converts to block patterns for windfinder's `html-to-block-theme`, and windfinder's `html-page-review` can review a page built from gleeman skills. Pre-split git history of the moved skills and agents is in windfinder's history; this repository starts fresh.

## Quick start

The same skills run in Mistral Vibe and in Claude Code — the Claude Code agents are generated from the Vibe profiles, so both follow the same instructions.

### Mistral Vibe

Point Vibe at the skills in `~/.vibe/config.toml`, and sync the agents (re-run after `git pull`):

```toml
skill_paths = ["~/code/gleeman/skills"]  # add "~/code/windfinder/skills" for the theme-building toolbox
```

```bash
mkdir -p ~/.vibe/agents && rsync -a ~/code/gleeman/agents/ ~/.vibe/agents/
```

### Claude Code

Install the plugin — skills and agents in one step:

```
/plugin install gleeman --marketplace imagewize/gleeman
```

Working from a clone instead? `claude --plugin-dir ~/code/gleeman/claude-code`. (Theme building: `/plugin install windfinder --marketplace imagewize/windfinder`.)

### Start working (both tools)

```
vibe --agent seo-content-writer                # Vibe: plan and draft a post
claude --agent gleeman:seo-content-writer      # Claude Code: same agent, namespaced
vibe --agent outreach-marketer                 # cold email + LinkedIn drafts (never sends)
```

More on the agents: [docs/agents.md](docs/agents.md).

## What's inside

| Kind | Count | |
|------|:-----:|---|
| [Skills](docs/skills.md) | 18 | Slash commands that research, draft, audit and clean content and outreach (Vibe and Claude Code) |
| [Agents](docs/agents.md) | 3 | Role profiles for `vibe --agent NAME`, each with a spawnable subagent copy, plus generated Claude Code subagents |

Skills by area: SEO, AI search & CRO (6) · Content & copy (5) · Outreach & sales (5) · Publishing hygiene & browser tooling (2). The full pipeline: [docs/skills.md](docs/skills.md).

## Documentation

[Skills](docs/skills.md) · [Agents](docs/agents.md) · [Install](docs/install.md) · [Sources](docs/sources.md) · [Credits](docs/credits.md) · [Changelog](CHANGELOG.md)

## License

[MIT](LICENSE.md) © Imagewize. Most skills are adapted from open-source collections and keep their own licenses (MIT, one Apache-2.0): see [credits](docs/credits.md) and [NOTICE.md](NOTICE.md).
