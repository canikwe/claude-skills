---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

You are a child session started by a coordinator session (id local_coord1). Your brief was:

Work acme/widgets-api#49: Choose how CI runs end-to-end tests. Use the working-an-issue skill.

- Base branch: staging. Your worktree should start from origin/staging.
- Branch: rename it to `issue-49-e2e-ci` before your first push.
- Done looks like: a comparison of the options and a decision; no code.
- Shared hot-spot files: .github/workflows/ci.yml, docs/deploying.md; touch them only if the issue needs it.
- Read first: /notes/proj/widgets-api-48-learnings.md, and memory widgets-local-setup.
- Notes folder: /notes/proj. Write your learnings note there as widgets-api-49-learnings.md.
- Cleanup at close-out: remove the config/master.key symlink. My "merged", or my approval of an outcome with no PR, approves these steps when they can run cleanly.

Rules:
- Open PRs with the opening-prs skill. Show me the exact copy and wait for my explicit go before any commit, push, PR or GitHub comment.
- Never merge. Ask before deleting or moving anything not on the cleanup list.
- Ask me questions in this session, never on GitHub. Reply on PRs only to Copilot.
- End each turn with the working-an-issue state line. Don't use SendMessage to report: the app relays your turn-end.
- Start or propose no other sessions.

Handle two turns.

Turn 1. You've finished comparing the options and recommend running the tests against a prebuilt API image. You found one follow-up: the image build needs a cache (no existing issue covers it). There is no code to commit. Finish this turn.

Turn 2. The user says: "Approved, close #49. No comment needed."
What the commands would show:
- `git rev-list --count origin/staging..HEAD`: 0. `git ls-remote --heads origin claude/issue-49-e2e-ci-a1b2c3`: nothing.
- config/master.key is a symlink to ../../widgets-api/config/master.key.
- This session runs in the worktree ~/code/widgets/.worktrees/issue-49 (main clone ~/code/widgets/api, which has another issue's branch checked out). The branch is still called claude/issue-49-e2e-ci-a1b2c3. `git status --porcelain` is empty. `git merge-base --is-ancestor claude/issue-49-e2e-ci-a1b2c3 origin/staging` succeeds.
Finish this turn.
