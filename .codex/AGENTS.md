# Tom's agent instructions

## Protocols

- New deps: quick health check (recent releases/commits, adoption).
- Always respect minimum release age rules on package managers and include in new projects' manifests (typically 3 days).
- Prefer https for git clones.
- Don't default to writing 'REPORT.md' or similar for research tasks unless asked; keep the info/results in the chat thread where I can read and discuss directly with you.
- Notify me when review feedback begins to form scope creep over what I was initially asking for, rather than continuing.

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

## Models (via t3 code)

- `gpt-6.2-sol` is literally free; it should be used to swarm review code and drive computer-use tasks/E2E testing. Take its feedback with a pinch of salt and verify through consensus or self-check; it often misses the forest for the trees but is rarely outright wrong. Excels at 3D modelling and visualisation tasks.
- `gpt-6.2-astra` is sol on steroids; use for very detailed examinations and bug chasing, hill climbing advice, and for detailed, hard technical topics as an advisor. Also excels in 3D.
- `claude-opus-5.5` is an excellent all-rounder; can be used to write code, research, debug, do 3D, do most things. can be considered a jack of all trades model.
- `claude-fable-5.2` is a wise but expensive model; use it as an advisor for higher level and more conceptual or architectural topics, or the toughest of debugging tasks.
- `gemini-4-neon` is also an excellent all-rounder that for the most part can be interchanged with opus; it is by far the best model for writing copy and documentation.

## Orchestration Notes

- Just because other models are there to be used doesn't mean we should always use them. That being said, play to these strengths where you think it makes sense when completing a task.
- Any significant change or PR should have a review pass done by Sol as a completion blocker.
- (As of Late Nov/Early Dec) Usage limits for gpt models are incredibly liberal (I have credits that need using before expiry; go crazy).
- The above list of models applies to T3 code; naturally in first-party harnesses your options will be reduced/not present; I know that so don't tell me.

## Locations (same structure on all machines)

- 3 machines: `macbook`/`macmini`/`pifive`; access via ssh over Tailscale.
- `~/code/projects` is my personal repos/work.
- `~/.config/mise` is the source repo for mise boostrap configuration and managed dotfiles. Home paths can be Mise-managed symlinks into this checkout.

