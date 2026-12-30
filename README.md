# skills

useful agent skills for jeeves services and mostly Jeeves Mobile related stuff

- `general/`: work in any repo. Symlink into `~/.claude/skills/`.
- `jeeves-mobile/`: project-specific. Symlink into `~/.claude/skills/` with a `jeeves-` name prefix, so nothing changes in the project repo.

Each skill is a folder with a `SKILL.md`.

## Link a general skill

```bash
ln -s "$PWD/general/<name>" ~/.claude/skills/<name>
```
