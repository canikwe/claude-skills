# claude-skills

User-level Claude Code skills. `~/.claude/skills` is a symlink to this clone, so whatever is checked out here is what every session loads.

## Changing a skill
1. Work in a worktree, not in this clone, so the live skills stay on `main` until the change merges:
   ```bash
   git worktree add ../claude-skills-<branch> -b <branch> origin/main
   ```
2. Add an entry to `CHANGELOG.md` under the date the PR merges (`## YYYY-MM-DD`), in Added, Changed or Fixed. Start it with the skill's name, like "opening-prs: …", or "Repo: …" for anything else.
3. Test a changed skill before its PR: run it on a few realistic cases without touching GitHub, and share the results for review.
4. Open a PR into `main` with the opening-prs skill. Never push to `main`.
5. After the PR merges, run `git pull` in this clone so the change goes live, then remove the worktree.

## Rules
- The `.gitignore` is an allowlist. A new file or skill folder stays private until it gets a `!/<name>` line there.
- Skills follow the writing-issues pattern: numbered steps in a fixed order, a literal template, good/bad examples, a self-check, and a step that shows the copy and waits for an OK before acting.
- Each skill's `description` says when to use it, since it's the only part loaded up front.
- No semantic versioning: skills load straight from this clone, so nothing pins a version. Revisit if they're packaged as a plugin.
