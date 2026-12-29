# AGENTS.md — gleeman

Instructions for coding agents (Mistral Vibe and others) working in this repository.

## What this repository is

Reusable AI instructions for content, marketing and sales work, maintained by Imagewize, in two kinds:

- **Vibe skills** — `skills/<name>/SKILL.md` are Agent Skills for Mistral Vibe. They run inside
  a project with Vibe's tools (`bash`, `read_file`, `grep`).
- **Vibe agents** — `agents/*.toml` are Vibe agent profiles, selectable with `vibe --agent NAME`
  once `agents/` is linked to `~/.vibe/agents`. Each loads skills on demand via the `skill` tool.

The WordPress theme-building half of the toolbox lives in the companion repository
[windfinder](https://github.com/imagewize/windfinder); this repo was split from it in
[#210](https://github.com/imagewize/windfinder/issues/210) (fresh git history here — the
moved folders' pre-split history is in windfinder). When work needs a windfinder skill
(for example `html-to-block-theme` to convert a `landing-page` output into a block theme, or
`html-page-review` to review the built page), say so and point at windfinder's
`skill_paths` entry; do not copy skills between the repos.

## Layout

```
gleeman/
├── AGENTS.md          # This file
├── .vibe/config.toml  # Vibe project settings for this repo
├── agents/            # Vibe agent profiles: agents/<name>.toml (linked to ~/.vibe/agents)
├── claude-code/       # Claude Code plugin: plugin.json, generated agents/*.md, skills -> ../skills
├── .claude-plugin/    # Claude Code marketplace manifest (points at claude-code/)
├── .github/workflows/ # checks.yml: runs the checks below on every pull request and on main
├── scripts/           # check-repo.py (links, frontmatter, counts, generated copies), build-claude-agents.py (TOML profiles -> Claude Code subagents), real-browser-driver.mjs + examples/ (drive the logged-in Chrome via the Real Browser MCP extension)
├── skills/            # Vibe skills: skills/<name>/SKILL.md
├── docs/              # User docs (skills, agents, install, sources, credits, sourcing plan)
├── README.md          # Short public overview: badges, counts, quick start
├── CHANGELOG.md
├── NOTICE.md          # Third-party material included in this repo
└── LICENSE.md         # MIT
```

## Working on Vibe agent profiles

- One profile per file: `agents/<name>.toml`; the file stem is the agent name for
  `vibe --agent <name>`. Vibe reads only `*.toml` from its agent directories, so a
  `README.md` in `agents/` is safe.
- Required keys: `display_name` and `description`; then `instructions` and optionally
  `agent_type` (`"agent"` by default, `"subagent"` for a model-spawned subagent).
- Every base profile also has a **generated** copy `agents/<name>-subagent.toml` with
  `agent_type = "subagent"`, so the model can spawn it via `agents.spawn` with
  `config_name = "<name>-subagent"` (plain `"agent"` profiles are rejected by spawn with
  `subagent_type_not_found`). Never edit a `-subagent.toml` by hand: change the base
  profile, then regenerate all copies with the loop in `agents/README.md` ("Spawnable
  subagent copies") and commit both. Subagent files are discovered at session start, so a
  running session needs `/reload` to see new ones.
- Scope the skills the agent may load with `enabled_skills = [...]` (same patterns as
  `config.toml`); the agent loads skills on demand via the `skill` tool — the profile never
  auto-loads them, so the `instructions` must say which skill to load for which task.
- Wire the directory in by syncing the files into Vibe's agents folder:
  `mkdir -p ~/.vibe/agents && rsync -a ~/code/gleeman/agents/ ~/.vibe/agents/`
  (re-run after `git pull`; no `--delete` if you keep private profiles there). Vibe searches
  `~/.vibe/agents` without config. A symlink (`ln -s … ~/.vibe/agents`) is the alternative —
  it stays current automatically but dangles silently if the repo moves, and private
  profiles added there land in this public repo. `agent_paths` also works but lives in user
  config, needs an absolute path (Vibe does not expand `~` there, unlike in `skill_paths`),
  and a `~/…` entry is silently skipped. Either way, if profiles go missing,
  `vibe --agent NAME` fails with `Agent 'NAME' not found`. Validate a new profile by parsing
  it as TOML and checking the keys above.

## Claude Code plugin

- `claude-code/` is the plugin root: `.claude-plugin/plugin.json`, `agents/*.md` and a
  `skills` symlink to `../skills` (an install from GitHub copies the real folder into the
  plugin cache). The marketplace manifest at `.claude-plugin/marketplace.json` lists it.
- `claude-code/agents/*.md` are **generated** from the base TOML profiles. Never edit them
  by hand: change `agents/<name>.toml`, then run `python3 scripts/build-claude-agents.py`
  and commit both. `--check` exits 1 when a generated file is stale. If a profile's wording
  changes so a swap in the script stops matching, the script warns; update `SWAPS`.
- Bump `version` in `claude-code/.claude-plugin/plugin.json` with every release (same
  number as the CHANGELOG), or installed plugins will not update.
- Validate with `claude plugin validate claude-code` and `claude plugin validate .`.
- Write new skill text tool-neutral where you can ("read the file", not `read_file`), so it
  works in both Vibe and Claude Code.

## Working on Vibe skills

- A skill is a directory with `SKILL.md`: YAML frontmatter with `name` (lowercase letters, digits
  and hyphens, at most 64 characters) and `description` (at most 1024), optionally
  `user-invocable`, `allowed-tools`, `license`, `compatibility` and `metadata`.
- Quote a `description` that contains `: ` (`description: "Audit: …"`). Unquoted, it is invalid
  YAML and Vibe skips the skill with `Invalid YAML frontmatter: mapping values are not allowed
  here`. Check a new or changed skill by parsing its frontmatter with a YAML parser, not by eye.
- `allowed-tools` documents intent only. Approvals come from the `[tools.bash] allowlist` in a
  project's `.vibe/config.toml`, and a project allowlist replaces the user-level one.
- Keep skills generic. Project-specific rules (voice, ICP, no-go topics) belong in the
  project's `AGENTS.md` / `.agents/` files — not in this repository.
- No client-identifiable data in a skill or agent profile: no real hostnames, SSH users, IP
  allowlists, credential hints or per-client skip lists. This repository is public. Use
  `example.com` / `user@example.com` placeholders.
- Commands a skill prescribes are plain single commands that fit an allowlist: no shell loops, no
  `$(…)`, no `python3` one-liners, and files are read with `read_file`.
- Skills that draft outreach (email, LinkedIn, proposals) are **manual only**: they draft text
  for the user to review and send by hand — never send, post, like, follow or connect.
- Projects carry copies of a skill. Bump `metadata.version` on every change so copies can be
  compared, and name the projects that need the new copy in the PR.

## Importing third-party skills

- Import only from MIT, Apache-2.0, CC0-1.0, BSD-2/3-Clause, Unlicense or public-domain sources.
  NonCommercial, ShareAlike, GPL, unlicensed and proprietary-derivative sources are reference-only.
  The policy is in `docs/external-skills-sourcing-plan.md`.
- Check the license of each artifact at the pinned commit, not only the repo-level license.
- Copy a per-skill upstream `LICENSE` into the skill directory when the source ships one, and
  set `license` and `metadata.source` (repo, path, pinned commit, license) in the frontmatter.
- Log every import in `docs/sources.md` and list it under "Third-party material" in `NOTICE.md`.

## Keeping the README in sync

- `README.md` is a short overview. Adding, renaming or removing a skill or agent profile
  changes: its row in `docs/skills.md` or `docs/agents.md` (with a **Source** column in the
  former), the count badges and the "What's inside" counts and "Skills by area" in
  `README.md`; the imported-skills count in `docs/principles.md` if you keep one; and the
  upstream list in `docs/credits.md` when a new source is added. `agents/README.md` lists
  agent profiles too. Keep the README short: details belong in `docs/`.

## Checks

- Run `python3 scripts/check-repo.py` before you open a PR (Python 3.11+ and PyYAML). It checks
  relative links and their headings, skill frontmatter, `enabled_skills`, the `-subagent.toml`
  copies, the README counts and the plugin version against the CHANGELOG.
- `.github/workflows/checks.yml` runs it on every pull request, with
  `python3 scripts/build-claude-agents.py --check` and a syntax check of every script.

## Commits and releases

- Semantic commit messages: `feat:`, `fix:`, `docs:`, `refactor:`, `chore:`.
- **Never** add "Generated by Mistral Vibe", a `Co-Authored-By` trailer or any other AI
  attribution to commits or PR descriptions.
- Work on a branch and merge into `main` through a PR. Open PRs with windfinder's
  `create-pull-request` skill: body via `--body-file`, never inline backticks in a double-quoted `--body`.
- Record every change in `CHANGELOG.md`, under `[Unreleased]` until a release.
- Releases: after merging, tag `main` as `vX.Y.Z` (no other prefix or suffix), then create a
  GitHub release summarizing the changes.
