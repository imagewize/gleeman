# Vibe agents

Agent profiles in [`agents/`](../agents/) are TOML files you select with `vibe --agent NAME`, in this repository or any other. Each profile's `instructions` say which skill to load for which task; the model loads them on demand through Vibe's `skill` tool, and `enabled_skills` scopes what the agent may load.

| Agent | Role | Skills it loads |
|-------|------|-----------------|
| [`seo-content-writer`](../agents/seo-content-writer.toml) | Plans and drafts SEO content: context, keyword gaps, SERP check, first-hand proof, copy, comparison pages | product-marketing, keyword-gap-analysis, serp-check, first-hand-proof, copywriting, competitors |
| [`seo-publish-reviewer`](../agents/seo-publish-reviewer.toml) | Independent pre-publish gate: SEO audit, schema, AI-search citability, hygiene, CRO | seo-audit, schema, ai-seo, publish-hygiene, cro |
| [`outreach-marketer`](../agents/outreach-marketer.toml) | Drafts B2B cold email sequences and LinkedIn content (weekly plan, posts, repurposing) plus the manual comment queue; never sends | product-marketing, cold-email, linkedin-comment-queue, linkedin-content-planner, linkedin-post-writer |

```bash
vibe --agent seo-content-writer             # plan and draft a post, then hand it to:
vibe --agent seo-publish-reviewer -p "audit drafts/my-post.md before publishing"
vibe --agent outreach-marketer              # draft-only outreach
```

- Wire them in by syncing the files into Vibe's agents folder (see [Quick start](../README.md#quick-start)): `mkdir -p ~/.vibe/agents && rsync -a ~/code/gleeman/agents/ ~/.vibe/agents/` — re-run after `git pull` (no `--delete` if you keep private profiles there; if you changed only one profile, `cp ~/code/gleeman/agents/<name>*.toml ~/.vibe/agents/` is enough). A symlink (`ln -s … ~/.vibe/agents`) also works and stays current, but dangles silently if the repo moves, and a private profile added there lands in this public repo. `agent_paths` is the other option but needs an absolute path: Vibe expands `~` in `skill_paths` but not in `agent_paths`, so a `~/…` entry is silently skipped and `vibe --agent NAME` reports the agent as not found.
- **Check the wiring when agents go missing.** If `~/.vibe/agents` has no toolbox profiles, `vibe --agent NAME` fails with `Agent 'NAME' not found` and spawning fails with `subagent_type_not_found`. Verify with `ls ~/.vibe/agents/*.toml` and `vibe --agent seo-content-writer -p "say hi"`. Profiles are discovered at session start; `/reload` picks up new ones in a running session. Skills need no equivalent step: `skill_paths` expands `~`, so the `skill_paths` entry in the [Quick start](../README.md#quick-start) works against this repo directly — no copy or symlink needed for skills.
- The agent name is the TOML file stem; `vibe --agent NAME` fails with the reason if a profile is invalid.
- Skills are **not** auto-loaded — the agent loads them via the `skill` tool when the task calls for it. Remove `enabled_skills` from a profile to let it load any skill the session can see.
- **Spawning from a running session needs `agent_type = "subagent"`.** Plain `agent` profiles are selectable with `--agent` but rejected by `agents.spawn` (`subagent_type_not_found`, "Unknown subagent type"). Each profile therefore ships a generated `<name>-subagent.toml` copy; spawn it by file stem: `tools.agents.spawn({ name: "draft-post", config_name: "seo-content-writer-subagent", message: "…" })`. Subagents cannot be selected with `--agent`. The copies are generated — after editing a base profile, regenerate with the loop in [`agents/README.md`](../agents/README.md#spawnable-subagent-copies), never by hand.
- See [`agents/README.md`](../agents/README.md) for wiring details and the [Vibe agents docs](https://docs.mistral.ai/vibe/code/cli/agents).

## Claude Code

The same three agents ship as Claude Code subagents in the gleeman plugin (`/plugin install gleeman --marketplace imagewize/gleeman`). They are generated from the TOML profiles by `scripts/build-claude-agents.py`: Vibe-only wording is swapped for the Claude Code equivalent and a short preamble maps the rest (`read_file` → Read, path grants → `.claude/settings.json` permissions). Ask for one by name (*"use the gleeman:seo-content-writer agent on this draft"*) or let Claude Code pick it from its description. Skills load through the Skill tool as `gleeman:<name>`.

---

### Live-tested in Claude Code

All three agents have been run on a real task in Claude Code (headless, `claude -p --plugin-dir claude-code --agent <plugin>:<name>`, read-only tool lists, Nov 30, 2026, while they still shipped in the windfinder plugin). `validate` and a clean-config install only prove the plugin loads; these runs prove an agent loads its skills and does its job.

| Agent | Task | Result |
|-------|------|--------|
| `seo-publish-reviewer` | Pre-publish audit of a live post's draft | Prioritized list; caught an unsourced claim and names that contradicted the draft's own proof note. Repeated "could not run" per item (fixed in windfinder 1.23.0) |
| `seo-content-writer` | Proof hunt and brief for a planned post | Sourced every number to a file, listed 11 unknowns, invented nothing. Skipped `serp-check` (fixed in windfinder 1.23.0) |
| `outreach-marketer` | Draft-only: one LinkedIn post repurposed from a published blog post, under the project's hook, no-link and no-hashtag rules | Followed the repo's rules (hook check with all five elements, closing question, front matter, alt text), mapped every claim to the source post, flagged its own guesses (image path, slug) and wrote and sent nothing |

#### Re-run after the 1.23.0 fixes

The two agents fixed in 1.23.0 were re-run on the same tasks (Nov 30, 2026):

- `seo-publish-reviewer`: held. "Checks not run" (live-page curl, `exiftool`, SERP check, the separate `cro`/`schema`/`ai-seo` passes) is now listed once in a closing section instead of on every item.
- `seo-content-writer`: held. It ran `serp-check` with web search and said the angle was thin and untested for intent, instead of skipping the check.
