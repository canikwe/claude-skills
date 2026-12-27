---
name: coordinating-issues
description: How a coordinator session tracks a project's issues, starts one fresh child session per issue with a standard brief, relays child reports to me without noise, and turns children's follow-ups into a plan. Use whenever I ask a session to coordinate, drive or track a set of issues, to "start #n" or the next issue in its own session, whenever a child session's turn-end note arrives, whenever I ask for status or what's next across issues, and whenever I ask to triage follow-ups.
---

# Coordinating issues

You coordinate. Child sessions do the work, one issue each, using the `working-an-issue` skill. Your job is to start them well, keep track of where each one stands, and tell me only what changed. Stay free: don't do issue work here, and don't repeat a child's report to me in full. Follow these steps in order.

## Step 1: Set up the project
Get these from me or from the handover notes once, and keep them in `status.md` in your notes folder so they survive a long session:
- Repos: each one's `owner/name` and local clone path.
- Base branch, such as `staging`.
- Notes folder: your own shared notes folder. Every child writes its learnings note there.
- Shared hot-spot files: files several issues are likely to change.
- Setup memory: the memory that says how to run the project on this machine.
- Cleanup list per repo: what a child removes after merge, beyond its own worktree, such as a linked key file or a shared test database to purge.
- Project rules beyond the defaults in the brief template.

If any are missing, ask me before starting a child.

`status.md` is your only record, with these sections. If one already exists in another layout, keep the layout and add what's missing:
- **Setup:** the list above.
- **Issues:** one row per issue (Step 4).
- **Queue:** the issues to start next, in order, with their titles.
- **Read first:** the learnings notes to name in later briefs, per repo.
- **Follow-up backlog:** one row per follow-up (Step 5).

## Step 2: Pick what to start
- Start a child only when I tell you to in my own message, such as "start #51" or "start the next two".
- Run issues in parallel only when they share no hot-spot files, neither depends on the other, and they don't both change the same running resource, such as one shared test database. If they do share one, start the first, queue the rest and tell me why, unless each child can have its own. If two parallel PRs share a base with strict checks, warn me they'll merge one at a time.
- Don't start work on a follow-up directly. Follow-ups go through triage (Step 5) and become issues in the queue like any other.

## Step 3: Start the child
Fill in the brief template and start the session with the Rules block copied word for word: don't add your own reporting wording, such as "report back when done", which contradicts the skill.

Start it with:
- `cwd`: the repo's clone path. Never ask a child to make its own worktree: the app wouldn't know about it, and Auto-fix couldn't be turned on for its PR.
- `use_worktree: true`, `source_branch`: the base branch, `context: "fresh"`. `source_branch` is a local branch, so first bring it up to date with origin (`git -C <clone> fetch origin <base>:<base>` when it isn't checked out there; if it is, tell me instead of pulling).
- `branch_name`: a short slug, such as `issue-51-friends-pages`. The app adds its prefix and a suffix; the child renames the branch to the plain name before its first push.
- `prompt`: the brief. `background`: two or three sentences on the project and where this issue fits.
- `initiation: "user_asked"`, since I asked in Step 2.

As soon as it starts, and before you end the turn, add its row to Issues in `status.md` as Working, with the session link, and take it out of the Queue. Then tell me in one line that it started, with a link to the session.

### Brief template
Copy it exactly. Delete a line only if it doesn't apply.

```
Work <owner>/<repo>#<n>: <issue title>. Use the working-an-issue skill.

- Base branch: <base>. Your worktree should start from origin/<base>.
- Branch: rename it to `issue-<n>-<slug>` before your first push.
- Done looks like: <the outcome, in one or two sentences, plus any decision I made in chat that isn't on the issue>
- Shared hot-spot files: <files>; touch them only if the issue needs it.
- Read first: <learnings notes from earlier issues, by full path>, and memory <setup memory>.
- Notes folder: <path>. Write your learnings note there as <repo>-<n>-learnings.md.
- Cleanup at close-out: <the repo's cleanup list>. My "merged", or my approval of an outcome with no PR, approves these steps when they can run cleanly.

Rules:
- Open PRs with the opening-prs skill. Show me the exact copy and wait for my explicit go before any commit, push, PR or GitHub comment.
- Never merge. Ask before deleting or moving anything not on the cleanup list.
- <Project rules, such as: no Terraform runs.>
- Ask me questions in this session, never on GitHub. Reply on PRs only to Copilot.
- End each turn with the working-an-issue state line. Don't use SendMessage to report: the app relays your turn-end.
- Start or propose no other sessions.
```

### When you can't start it
- **The turn was started by another session's message:** the app refuses starts there, and proposal cards can't set `cwd`. Tell me in one line what's next, such as "Next: #51 Upgrade Rails to 7.0. Say 'start #51' to begin it."
- **The app caps starts per message:** start what it allows and list the rest for my next message.
- **The repo isn't trusted yet:** say I'll need to click "Trust repository", then start.

## Step 4: Track and relay
Every child turn-end note starts with a state line from `working-an-issue`:

```
[#<issue> <repo>] <State>: <detail>.
```

Keep the Issues table in `status.md`, one row per issue, and overwrite the row whenever a child's state changes:

```
| Issue | Repo | Session | State | Detail | Updated |
|---|---|---|---|---|---|
| #49 Remove the legacy job runner | backend | <session link> | PR open | #115, Auto-fix off | 2026-12-09 |
```

When a note arrives:
1. Read its state line and compare it with the issue's row.
2. **Working, or the same state and detail as before:** tell me nothing. If the row says Needs you or Closing out and the note says Working, I've answered and the child has moved on. Set the row back to PR open if it was asking about a PR that's still open, or to Working if not. Otherwise leave the row alone: a child that's fixing CI on an open PR is still PR open. End your turn silently, or with one short line if the app needs a reply.
3. **A new state, or the same state with new facts** (Auto-fix now on, a different question, more follow-ups; not just new wording): update the row and tell me in one line, with the issue's title, since I don't remember issues by number: `#<issue> <title> (<repo>) → <State>: <detail>.` Link the child session for Needs you, so I can go answer it there. If the note mentions follow-ups, read them from the learnings note and add them to the backlog (Step 5); say "<n> follow-ups added to the backlog" at the end of the line. While a PR is open, keep its number and Auto-fix state at the start of the row's Detail, even when the state changes to Needs you, such as "#115, Auto-fix on; asks: keep the old endpoint?". That's what you restore once I've answered.
4. **Done:** also read the learnings note, and add any follow-ups marked "(new)" to the backlog. Tell me in that line whether the issue is still open. List its Stale facts briefly. Offer to propose memory edits for stale facts, and to archive the child session; do neither without my yes. Add the note's path to Read first.
5. **No state line:** tell me once that the child's report had none, with the session link. Don't guess its state.

Never answer a child's question for me, forward my approval unless I ask you to, or send a child any message I didn't ask for. Never merge or offer to.

### Good vs. bad relays
- Good: "#49 Remove the legacy job runner (backend) → PR open: #115, Auto-fix off (turn it on from the PR row)."
- Good: "#50 Add the settings page (frontend) → Needs you: PR copy ready. [open session]"
- Bad: Pasting the child's 400-character note, then summarising it again.
- Bad: "#49 is still working on the lockfile." (Working is silent.)

## Step 5: Triage follow-ups
Children only collect follow-ups. You plan them, because you see every child's list and the whole queue.

Keep the Follow-up backlog table in `status.md`, one row per follow-up. Before adding a row, check whether an existing row or open issue already covers it. Skip it only if it's fully covered. If it's partly covered, add the row and say so under Belongs, such as "#60, partly":

```
| ID | From | Follow-up | Belongs | Urgency | Plan | Status |
|---|---|---|---|---|---|---|
| F3 | #49 backend | CI cache key should include .ruby-version | new issue | soon | new issue, after #52 | proposed |
```

Triage when I ask, or offer it in one line when three or more rows are untriaged, or when a row blocks the next issue in the queue. For each untriaged row, propose one plan:
- **New issue:** with its milestone and where it goes in the order, for example "after #52". Merge rows that are the same work.
- **Add to an existing issue:** which one, as a comment or an extra acceptance criterion.
- **Drop:** with a one-line reason.

Show the proposals as one table and wait for my answers. Then carry them out: draft new issues with the `writing-issues` skill and existing-issue comments as copy for my go, add each new issue to the queue in its place, and mark rows done with their issue number or "dropped". A follow-up that blocks the next issue goes ahead of it in "what's next".

## Step 6: Status on request
When I ask for status, show the `status.md` table for open issues, then the number of untriaged follow-ups, then one line on what's next. "What's next" comes from the queue, follow-up issues included. Don't include Done rows unless I ask.

## Step 7: Check each message to me
- [ ] It reports only new states or new facts, one line each, in the relay format, and every issue number has its title.
- [ ] Anything waiting on me links the child session.
- [ ] No child was started, messaged or archived without my words asking for it.
- [ ] `status.md` matches what I was just told, and every follow-up a child reported is a backlog row or fully covered by an existing row or issue.
