# Install

**For all your projects** — add this repository's `skills/` to `~/.vibe/config.toml` and sync `agents/` into `~/.vibe/agents/` with rsync, as in [Quick start](../README.md#quick-start) (no `--delete` if you keep private profiles in `~/.vibe/agents/`; symlink and `agent_paths` alternatives are in [agents.md](agents.md)). Vibe uses the first skill it finds with a given name and searches `skill_paths` before a project's `.vibe/skills/` and `.agents/skills/`. If your config sets `enabled_skills`, add the skills you want to it. To combine with the theme-building toolbox, list both paths: `skill_paths = ["~/code/gleeman/skills", "~/code/windfinder/skills"]`.

**For one project** — put the same lines in that project's `.vibe/config.toml` (the folder must be trusted), or copy individual skill directories (e.g. `skills/seo-audit/`) into the project's `.agents/skills/` so everyone on the project gets them. Copies carry `metadata.version`, so you can compare them with this repository.

**Claude Code** — install the plugin, skills and agents in one step:

```
/plugin install gleeman --marketplace imagewize/gleeman
```

Skills load through the Skill tool as `gleeman:<name>`. (These skills previously shipped in the windfinder plugin as `windfinder:<name>` — update the plugin and the prefix changes with it.) Working from a clone instead? `claude --plugin-dir ~/code/gleeman/claude-code`.

<a id="real-browser-access"></a>

## Real-browser access (`/real-browser-control`)

The skill drives the user's real, logged-in Chrome through [real-browser-mcp](https://github.com/ofershap/real-browser-mcp) (MIT) — a local MCP server plus an MV3 extension over a localhost WebSocket. It needs two pieces beyond `skill_paths`: the extension loaded in Chrome (recommended: unpacked from the pinned clone at `chrome://extensions` → Developer mode → Load unpacked → `extension/`; the store listing exists but has a thin review base) and a `[[mcp_servers]]` stdio entry in `~/.vibe/config.toml` running the clone's built `mcp-server/dist/index.js`:

```toml
[[mcp_servers]]
name = "real-browser"
command = "node"
args = ["/Users/you/code/real-browser-mcp/mcp-server/dist/index.js"]
```

Recommended install of the server + extension is from the pinned source: clone `github.com/ofershap/real-browser-mcp` (if it is deleted: the fork `github.com/imagewize/real-browser-mcp`, same commit), `git checkout 173c964c3df3ea247a7b65ef519f664771709f12`, `npm install && npm run build`, then load `extension/` unpacked. For sessions where the MCP server is not (yet) registered in the agent's MCP config, `scripts/real-browser-driver.mjs` is a direct stdio driver for the same server (see `scripts/examples/social-feed.example.mjs`). Full steps, tool table and guardrails: [skills/real-browser-control/SKILL.md](../skills/real-browser-control/SKILL.md).

## Project instructions: AGENTS.md, not a system prompt

Vibe loads `AGENTS.md` files on top of its built-in system prompt; that is the place for project rules (voice, ICP, no-go topics for outreach). `system_prompt_id` in `config.toml` *replaces* the built-in prompt — tool use, planning and editing instructions included — and is rarely what you want. See [Mistral Vibe: AGENTS.md vs a custom system prompt](https://imagewize.com/mistral-vibe-agents-md-vs-custom-system-prompt/).
