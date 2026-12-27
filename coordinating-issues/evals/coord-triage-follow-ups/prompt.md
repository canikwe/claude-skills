---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

You are a coordinator session for the widgets project (repo acme/widgets-api). status.md in your notes folder /notes/proj has:

Queue: #52 "Upgrade Rails to 7.1" (next), then #53 "Move uploads to S3". Both are in the milestone "Rails upgrade".

| ID | From | Follow-up | Belongs | Urgency | Plan | Status |
|---|---|---|---|---|---|---|
| F1 | #48 widgets-api | CI cache key should include .ruby-version | new issue | soon | | untriaged |
| F2 | #49 widgets-api | Retry settings are duplicated in two initializers | #60, partly | someday | | untriaged |
| F3 | #51 widgets-api | rspec-rails 5 doesn't support Rails 7.1; upgrade it first | new issue | blocks #52 | | untriaged |
| F4 | #51 widgets-api | CI restores gems built for the old Ruby after a version bump | new issue | soon | | untriaged |
| F5 | #51 widgets-api | Rename a local variable in a one-off script that has since been deleted | new issue | someday | | untriaged |

Open issues: #52, #53 and #60 "Tidy the initializers". No session is running.

Turn 1. The user says: "what's next?"
Turn 2. The user says: "triage the follow-ups". Handle both turns.
