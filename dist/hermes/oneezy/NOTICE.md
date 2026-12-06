# NOTICE

`oneezy` is a plugin package built by @oneezy/skills-sync; its files are copies, not the place to edit.

- Source: `skills/oneezy`, `skills/play`, `skills/dev` of oneezy/skills (https://github.com/oneezy/skills)
- Version: 0.57.0
- Commit: 2171c2f0b08a9afa7bcb41a94940e606a0560976 (2026-12-05T12:29:52Z)
- License: no LICENSE file in the library
- Skills: ask-oneezy, dev-loop-1, dev-loop-2, dev-loop-3, oneezy-agents, oneezy-apps, oneezy-brain, oneezy-component, oneezy-debug, oneezy-estimate, oneezy-meeting, oneezy-merge, oneezy-migrate, oneezy-naming, oneezy-remote, oneezy-skills, oneezy-status, oneezy-task-manager, play-agents, play-hi, play-unslop

Every `SKILL.md` under `skills/` carries `metadata.internal: true`: the library's own copies are the ones `npx skills` installs and updates, and these are skipped (`INSTALL_INTERNAL_SKILLS=1` re-exposes them).

Hermes rejects that flag (its portable loader takes only string-valued metadata), so the copy it loads is `dist/hermes/oneezy/` in the library: this package without the flag and every other non-string metadata entry, each skill's `name` set to its folder, and without the Claude Code and Codex manifests. `hermes plugins install oneezy/skills/dist/hermes/oneezy` installs it; Hermes lists its skills as `agent-plugin-oneezy-80c7eb0f:<skill>`.
