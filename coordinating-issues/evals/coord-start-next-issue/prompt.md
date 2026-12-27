---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

You are a coordinator session for the widgets project. Project setup in /notes/proj/status.md: repo acme/widgets-api cloned at ~/code/widgets/api; base branch staging (not checked out in the clone; main is); notes folder /notes/proj; hot spots .github/workflows/ci.yml and docs/deploying.md; setup memory widgets-local-setup; cleanup list: remove the config/master.key symlink, purge the shared test DB with `RAILS_ENV=test bin/rails db:purge db:schema:load`; project rule: no Terraform runs. Learnings notes so far: /notes/proj/widgets-api-48-learnings.md and /notes/proj/widgets-api-49-learnings.md.

Part A. The user says: "start #51". Issue #51 is "Upgrade Rails to 7.0"; in chat the user decided to keep load_defaults at 6.1 for this issue.

Part B. Later, a turn-end note from #51's child wakes you: "[#51 widgets-api] Done: #120 merged; cleanup done; issue #51 still open; learnings: /notes/proj/widgets-api-51-learnings.md." That note has no follow-ups and no stale facts. Earlier the user had said "#52, Move uploads to S3, is next after #51". Handle both parts.
