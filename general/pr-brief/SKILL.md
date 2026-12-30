---
name: pr-brief
description: >-
  Summarize the current branch diff and produce a PR description as a
  copy-paste markdown code block, using the current repo's own pull request
  template and conventions. Use when the user asks for a PR description, PR
  brief, or copy-paste PR body without opening a PR on GitHub.
---

# PR brief (copy-paste body)

## When this applies

The user wants a **PR description to copy into GitHub**, not necessarily `gh pr create`. Examples: “write a PR desc”, “pr brief”, “fill the PR template for this branch”.

This skill is repo-agnostic. Discover the repo's conventions every time; never assume them.

## Steps

1. **Discover repo conventions** (run from the repo root, `git rev-parse --show-toplevel`):
   - **PR template**, first match wins (case-insensitive):
     - `.github/pull_request_template.md`, `.github/PULL_REQUEST_TEMPLATE.md`
     - `pull_request_template.md`, `PULL_REQUEST_TEMPLATE.md`, `docs/pull_request_template.md`
     - a single file inside `.github/PULL_REQUEST_TEMPLATE/` (if several, pick the one matching the change or ask)
   - **Agent/contributor docs** that may define PR title, commit, or body rules: `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `.cursor/rules/*`. Skim for a "Pull Requests" / "Commit" section.
   - **Base branch**, in order: user-named → rules found above → `git symbolic-ref --short refs/remotes/origin/HEAD` → `development`/`develop`/`main`/`master`, whichever exists on `origin`.
   - **Title convention**: from the docs above, or infer from `git log <base>..HEAD --oneline` and recent merged titles (e.g. Conventional Commits, ticket prefix like `[MP-1234]`).

2. **Gather context** (shell):
   - `git branch --show-current`
   - `git log <base>..HEAD --oneline` (commit story)
   - `git diff <base>...HEAD` (full branch diff; use `...` merge-base syntax)

   If the working tree has uncommitted changes the user cares about, mention them or include `git diff` / `git diff --cached` when they asked to include WIP.

3. **Read the template** found in step 1. **Use the same section headings and order** as in that file. Do **not** invent extra sections.
   - No template found: use a minimal `## Summary` / `## Changes` / `## Testing` body and say in the line before the block that no repo template was found.

4. **Fill the template** from the diff and commits, adapting to whatever sections exist:
   - Problem / motivation / context: what was wrong or missing; one short paragraph or a few bullets.
   - Solution / changes: what changed and why; concrete, no filler (“This PR…”, “In this change…”).
   - Reviewer focus / notes: 1–3 bullets with paths (and line hints when useful), e.g. `src/foo/bar.tsx:42`.
   - References / ticket / issue: infer from branch name or commits (Linear `ABC-123`, Jira, `#123`); otherwise leave a placeholder or `-`.
   - Screenshots / testing / checklist: `-` unless the change is visual and the user provided assets, or the diff clearly shows tests. Do not tick checklist boxes you can't verify.
   - Follow any per-section instructions the repo docs give (e.g. “mark non-applicable sections with `-`”).

5. **Suggested PR title** (outside the code block): one line following the convention found in step 1. Infer type and ticket from branch/commits when possible; use the repo's no-ticket placeholder if it defines one.

## Output (required)

Deliver **one fenced markdown code block** containing **only** the filled PR body (sections from the template). Rules:

- Omit HTML comments from the template file.
- Keep placeholder `-` where a section does not apply.
- Do **not** wrap the code block in extra commentary inside the fence.
- Before the code block: one short line like “Copy the block below into the PR description.”
- After the code block: optional one-line title suggestion.

Example shape (headings come from the repo's template; content is illustrative):

Copy the block below into the PR description.

```markdown
## Problem

...

## Solution

...

## Reviewer focus areas

- `path/to/file.ts:10`

## References

-

## Screenshots

-
```

**Suggested title:** `feat: short description`

## Do not

- Assume headings, base branch, or title format from another repo.
- Paste a long narrative instead of reading the diff.
- Duplicate template sections outside the single code block.

## Style

Concise; bullets over walls of text. The diff is the source of truth—summarize, don’t transcribe every file.
