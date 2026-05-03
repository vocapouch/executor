# executor — Claude Executor Droplet Scripts

This submodule is a stub. It will be filled out by a dedicated subtask.

## Purpose

Scripts and configuration for the DigitalOcean droplet that runs Claude Code:

- `agent-server.ts` — any server-side process needed on the executor (setup, health checks, etc.)
- tmux session management conventions (sessions named after Linear issue IDs, e.g. `VOC-12`)
- Log path: `/logs/<issue-id>.log` (gzipped on cleanup)

See the root `CLAUDE.md` for full project context and cross-cutting rules.
