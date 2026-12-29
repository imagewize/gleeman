# Vibe agent profiles

TOML agent profiles for [Mistral Vibe](https://docs.mistral.ai/vibe/). Each profile is a
role agent that loads the toolbox `skills/` on demand through Vibe's `skill` tool — the
profile's `instructions` say which skill to load for which task, and `enabled_skills`
scopes what the agent may load.

## Profiles

| Profile | Agent name | Role | Skills it loads |
|---------|-----------|------|-----------------|
| [seo-content-writer.toml](seo-content-writer.toml) | `seo-content-writer` | Plans and drafts SEO content: context, keyword gaps, SERP check, first-hand proof, copy, comparison pages | product-marketing, keyword-gap-analysis, serp-check, first-hand-proof, copywriting, competitors |
| [seo-publish-reviewer.toml](seo-publish-reviewer.toml) | `seo-publish-reviewer` | Independent pre-publish gate: SEO audit, schema, AI-search citability, hygiene, CRO | seo-audit, schema, ai-seo, publish-hygiene, cro |
| [outreach-marketer.toml](outreach-marketer.toml) | `outreach-marketer` | Drafts cold email sequences and LinkedIn content (weekly plan, posts, repurposing) plus the manual comment queue; never sends | product-marketing, cold-email, linkedin-comment-queue, linkedin-content-planner, linkedin-post-writer |

## Wiring them into any repository

Vibe always searches `~/.vibe/agents/` for agent profiles, with no config needed. **Sync
the TOML files there** — the recommended wiring, because copies survive the repo moving
and keep private profiles of your own out of this public repository:

```bash
mkdir -p ~/.vibe/agents
rsync -a ~/code/gleeman/agents/ ~/.vibe/agents/
```

Syncs go stale, so re-run the `rsync` after every `git pull` of this repository. Don't add
`--delete` unless `~/.vibe/agents/` holds only toolbox profiles — it would delete private
ones. (`rsync` is not in a base macOS install; `brew install rsync` if it's missing, or
fall back to `cp ~/code/gleeman/agents/*.toml ~/.vibe/agents/`.) Changed only one
profile? Syncing is not needed — copy that single file (after regenerating its
`-subagent` copy, see below): `cp ~/code/gleeman/agents/<name>*.toml ~/.vibe/agents/`.

Skills are wired differently and need **no** copy or symlink: `skill_paths` (below) expands
`~`, so pointing it at this repository's `skills/` works as is. The copy/symlink caveats
above apply to agent directories only, because `~/.vibe/agents` is a searched directory,
not a config path, and `agent_paths` does not expand `~`.

Add the skills the profiles load to `~/.vibe/config.toml` (user-level, so it applies in
every project) — alongside windfinder's when you use both toolboxes:

```toml
skill_paths = ["~/code/gleeman/skills", "~/code/windfinder/skills"]
```

**Symlink alternative, and its pitfall.** `ln -s ~/code/gleeman/agents ~/.vibe/agents`
works and stays current with `git pull` on its own, but it dangles silently if the repo
moves or is renamed, and anything that replaces the link with a real directory makes every
profile in this repo disappear without a word: `vibe --agent NAME` fails with
`Agent 'NAME' not found`, and spawning one fails with `subagent_type_not_found`. It also
means a private profile you add to `~/.vibe/agents` lands in this public repository. If you
symlink, verify with `ls -la ~/.vibe/agents` (must show the link) and
`vibe --agent seo-content-writer -p "say hi"`.

**`agent_paths` alternative:** Vibe also reads profiles from directories listed in
`agent_paths`, but it does not expand `~` there (it does in `skill_paths`). A `~/code/...`
entry is treated as a path relative to the working directory and silently skipped, so use
an **absolute** path (`/Users/.../code/gleeman/agents`) in your own `~/.vibe/config.toml` —
a repository cannot register itself this way, since the setting is user config.

Profiles are discovered when a session starts, so after adding or changing a profile in a
running interactive session, run `/reload` before using it.

Then, from any repository:

```bash
vibe --agent seo-content-writer
vibe --agent outreach-marketer -p "draft three follow-ups for this prospect"
```

Vibe discovers only `*.toml` files in its agent directories, so this README is ignored by
the loader. The agent name is the file stem.

## Spawnable subagent copies

Vibe has two kinds of profiles. `agent_type = "agent"` (the default) profiles are
user-facing: selectable with `vibe --agent NAME`, but **not spawnable** — calling
`agents.spawn` with their `config_name` fails with `subagent_type_not_found` ("Unknown
subagent type"). Only `agent_type = "subagent"` profiles are offered to the model for
spawning, and those cannot be selected with `--agent`.

So every base profile has a generated copy next to it, `agents/<name>-subagent.toml`,
identical except `agent_type = "subagent"` and a ` (subagent)` suffix in `display_name`.
Spawn one from a running session by its file stem:

```ts
await tools.agents.spawn({
  name: "draft-post",
  config_name: "seo-content-writer-subagent",
  message: "Draft …",
});
```

Subagents run with the session's model and hooks, and `enabled_skills` still scopes which
skills they may load. They are discovered at session start, so `/reload` after adding one.

**The copies are generated — never edit them by hand.** After changing
`agents/<name>.toml`, regenerate its copy:

```bash
cd ~/code/gleeman/agents
for f in *.toml; do case "$f" in *-subagent.toml) continue;; esac
  n="${f%.toml}"
  { echo "# Spawnable copy of ${n}.toml — generated; do not edit by hand. Regenerate after changing ${n}.toml (see README.md in this directory)."
    sed -e "s/^display_name = \"\(.*\)\"$/display_name = \"\1 (subagent)\"/" \
        -e 's/^agent_type = "agent"$/agent_type = "subagent"/' "$f"
  } > "${n}-subagent.toml"
done
```

## Notes

- Skills are loaded on demand by the model via the `skill` tool — a profile does not
  auto-load them. `enabled_skills` in a profile narrows which skills that agent may
  load; remove it to let the agent load any skill the session can see.
- No client-identifiable data in an agent profile: no real hostnames, credentials or
  per-client skip lists. This repository is public; use `example.com` placeholders.
