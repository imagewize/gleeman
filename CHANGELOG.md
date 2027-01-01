# Changelog

All notable changes to the gleeman repository will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.1] - 2027-01-02

### Changed

- `real-browser-control` 1.4.1: names the fork `imagewize/real-browser-mcp` as the fallback for the install, at the same audited commit, for when the upstream repository is deleted.

## [1.1.0] - 2026-12-30

### Added

- New skill `wp-site-recon` 1.0.0 ([#3](https://github.com/imagewize/gleeman/issues/3)): read-only recon of an existing WordPress site from its public URL — domain and hosting (WHOIS, nameservers, certificate expiry), stack (WordPress version, parent/child theme, classic vs block theme, plugins from page source, `readme.txt` and `/wp-json/` namespaces), theme upkeep, Wayback URL history and a saved page snapshot — before quoting a rebuild, migration or takeover. Complements `seo-audit`, `ai-seo` and `serp-check`.

## [1.0.0] - 2026-12-29

### Added

- Initial release: the content, marketing and sales half of the toolbox, split from [windfinder](https://github.com/imagewize/windfinder) ([imagewize/windfinder#210](https://github.com/imagewize/windfinder/issues/210)). This repository starts with fresh git history; the moved folders' pre-split history is in windfinder's history.
- **Skills (18):** `ai-seo`, `cold-email`, `competitors`, `copywriting`, `cro`, `first-hand-proof`, `keyword-gap-analysis`, `landing-page`, `linkedin-comment-queue`, `linkedin-content-planner`, `linkedin-post-writer`, `product-marketing`, `publish-hygiene`, `real-browser-control`, `schema`, `seo-audit`, `serp-check`, `upwork-proposal` — with their per-skill `LICENSE` files, pinned-commit `metadata.source` and import log in `docs/sources.md`. Changed in the move: `upwork-proposal` 1.0.2 (install command and `gleeman:` prefix, `metadata.source`); `first-hand-proof`, `keyword-gap-analysis`, `seo-audit`, `serp-check` 1.0.1 and `linkedin-comment-queue` 1.3.1 (`metadata.source` only).
- **Agents (3):** `outreach-marketer`, `seo-content-writer`, `seo-publish-reviewer` — Vibe profiles (`agents/*.toml` plus generated `-subagent.toml` copies) and generated Claude Code subagents.
- **Claude Code plugin + marketplace entry:** `/plugin install gleeman --marketplace imagewize/gleeman`. The moved skills change prefix from `windfinder:<name>` to `gleeman:<name>`; users who installed windfinder before the split update once. Working from a clone: `claude --plugin-dir ~/code/gleeman/claude-code`.
- **Mistral Vibe wiring:** `skill_paths = ["~/code/gleeman/skills"]` in `~/.vibe/config.toml`, and `rsync -a ~/code/gleeman/agents/ ~/.vibe/agents/`. Projects that use both toolboxes list both skill paths; windfinder keeps theme building.
- `scripts/real-browser-driver.mjs` + `scripts/examples/` (drive the logged-in Chrome via the Real Browser MCP extension, used by `real-browser-control`), `scripts/check-repo.py` (links, frontmatter, counts, generated copies), `scripts/build-claude-agents.py` (TOML profiles → Claude Code subagents) and the `checks.yml` workflow.
- Docs: `README.md`, `docs/skills.md`, `docs/agents.md`, `docs/install.md`, `docs/sources.md`, `docs/credits.md`, `docs/external-skills-sourcing-plan.md`, `NOTICE.md`, `AGENTS.md`. Related issue [imagewize/windfinder#162](https://github.com/imagewize/windfinder/issues/162) transferred here.
