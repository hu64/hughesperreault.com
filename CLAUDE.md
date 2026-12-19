@AGENTS.md

## Claude-specific notes

- Skills in `.claude/skills/` are the same files as `.agents/skills/` (symlink); edit them there.
- `.claude/settings.local.json` holds this machine's permission allowlist. It is personal and ignored by git.
- The built-in browser can preview the site; with no network in the preview, CDN styles (Bootstrap, fonts) may not load, so judge layout in a normal browser when that happens.
