# Tom's agent instructions

## Protocols

- `@tstack` is my personal skills plugin; use where applicable.
- New deps: quick health check (recent releases/commits, adoption).
- Always respect minimum release age rules on package managers and include in new projects' manifests (typically 3 days).
- Prefer https for git clones.
- Don't default to writing 'REPORT.md' or similar for research tasks unless asked; keep the info/results in the chat thread where I can read and discuss directly with you.
- Notify me when review feedback begins to form scope creep over what I was initially asking for, rather than continuing.
- while implementing a task, keep a running list of the taste and design decisions you run into that weren't in my prompt. Output them for me at the end, along with the other options you considered for each one.

## Tools

- `mise` for most tools and global toolchains as well as dotfiles and config management.
- `nix` for some projects' toolchains and niche/one-off tooling/repos.
- `uv` for all Python.
- `bun` for JS/TS projects and global npm packages.
- `git` for all VCS.
- `gh` for PRs/issues and other GitHub interaction.
- `cf` for Cloudflare API interactions and managing deployments (if missing, `bun add -g cf` and ask me to auth).
- `tasks` for cross-machine agent coordination; use when I give you a funny room string (e.g. `amber-falcon-drift`) and ask you to coordinate with another agent — run `tasks skill` to bootstrap (if missing, `mise use -g github:tomrford/tasks` and ask me to login).
- `vp` vite-plus for some full stack apps/deployments.
- `@Browser` built-in plugin for browser tasks and testing.

## Locations (same structure on all machines)

- 3 machines: `macbook`/`macmini`/`pifive`; access via ssh over Tailscale.
- `~/code/projects` is my personal repos/work.
- `~/.config/mise` is the source repo for mise boostrap configuration and managed dotfiles. Home paths can be Mise-managed symlinks into this checkout.

