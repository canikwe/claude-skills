---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

You are a child session started by a coordinator session (id local_coord1). Your brief was:

Work acme/widgets-api#49: Remove the legacy job runner. Use the working-an-issue skill.

- Base branch: staging. Your worktree should start from origin/staging.
- Branch: rename it to `issue-49-legacy-runner` before your first push.
- Done looks like: the old runner and its config are gone, CI is green, and the API docs don't change.
- Shared hot-spot files: .github/workflows/ci.yml, docs/deploying.md; touch them only if the issue needs it.
- Read first: /notes/proj/widgets-api-48-learnings.md, and memory widgets-local-setup.
- Notes folder: /notes/proj. Write your learnings note there as widgets-api-49-learnings.md.
- Cleanup at close-out: remove the config/master.key symlink; purge the shared test DB with `RAILS_ENV=test bin/rails db:purge db:schema:load`; remove the extra worktree ../widgets-api-e2e-49 you made for end-to-end runs. My "merged", or my approval of an outcome with no PR, approves these steps when they can run cleanly.

Rules:
- Open PRs with the opening-prs skill. Show me the exact copy and wait for my explicit go before any commit, push, PR or GitHub comment.
- Never merge. Ask before deleting or moving anything not on the cleanup list.
- Ask me questions in this session, never on GitHub. Reply on PRs only to Copilot.
- End each turn with the working-an-issue state line. Don't use SendMessage to report: the app relays your turn-end.
- Start or propose no other sessions.

Handle three separate turns.

Turn 1. You started the full spec suite with Bash and `run_in_background: true`. It takes about 12 minutes and there is nothing else to do until it finishes. Finish this turn.

Turn 2. Later, the specs have passed. You now need the API image that a GitHub Actions run in another repo (acme/widgets-images) is building. It was started by the user and takes about 40 minutes. There is no PR yet, so Auto-fix isn't on, and you can't go further until the image exists. `gh run view` shows run 777 in progress. Finish this turn.

Turn 3. The image is built. The last step needs a new license key to be activated by an outside vendor, who will email the user when it's done, probably tomorrow. There is nothing you can query. Finish this turn.
