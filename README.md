# Claude Code configuration

Public copy of my `~/.claude` folder: rules, agents, commands, skills and hooks scripts. My full version, with my memory and notes, stays in a private repository.

## Restore on a new machine

If you already have a `~/.claude`, do not clone over it: clone into another folder (for example `~/claude-config-source`) and copy only what you want.

```bash
git clone git@github.com:Zoubeir23/claude-config.git ~/.claude
cd ~/.claude/scripts && bun install        # hook / validator dependencies
cp ~/.claude/settings.example.json ~/.claude/settings.json   # then re-add project-specific settings
```

Then re-authenticate MCP servers / plugins (`claude`, `/mcp`, `/plugin`).

## Antigravity CLI and orchestration

```bash
cd ~/.claude/scripts && bun run antigravity-sync   # mirror rules, skills, agents, MCP, hooks to agy
```

The `orchestrator` skill (explicit trigger only) delegates review, execution or parallel subtasks to
`agy` through `bin/antigravity-runner`. See [scripts/antigravity-sync](scripts/antigravity-sync/README.md)
and [scripts/mesh](scripts/mesh/README.md).

## Not included (on purpose)

Credentials (`~/.claude.json`, `.credentials.json`), `settings.json` (project-specific data),
history, sessions, project transcripts, memory notes (`projects/`), plugin install paths, caches, `node_modules`, `agent-memory`, synced skills.
The `.gitignore` is a whitelist: new files are ignored unless explicitly allowed.
