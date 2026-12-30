# Skills

My source of truth for agent skills.

- `general/`: work in any repo. Symlink into `~/.claude/skills/`.
- `jeeves-mobile/`: project-specific. Symlink into that project's `.claude/skills/` and list the link in its `.git/info/exclude`.

Each skill is a folder with a `SKILL.md`.

## Link a general skill

```bash
ln -s "$PWD/general/<name>" ~/.claude/skills/<name>
```

Never commit keys, `.env` values, keystores or certificates.
