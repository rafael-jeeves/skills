# AGENTS.md

Agent skills repo. `README.md` covers layout and linking.

## Rules

- This repo is public. Never add secrets, `.env` values, keystores, certificates or internal URLs.
- `general/` skills must work in any repo. Put project-specific skills in `jeeves-mobile/`.
- Each skill is a folder with a `SKILL.md` that has `name` and `description` frontmatter.
- Link skills into `~/.claude/skills/`. Never change a project repo to install one.
- Never commit or push without explicit instruction.
- Commits and PR titles: `feat|fix|chore: short description`.
- PR body: follow `.github/pull_request_template.md`.
