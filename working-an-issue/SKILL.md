---
name: working-an-issue
description: How a per-issue child session works, reports to its coordinator and closes out, after a merge or when an issue ends without a PR. Use whenever a session was started by another session to work one GitHub issue (its first message is a brief naming an issue, a repo and a coordinator), whenever such a session ends a turn, whenever I say a PR is "merged" in it, and whenever I approve the outcome of an issue that has no PR or tell it to close the issue, even if the brief doesn't name this skill.
---

# Working an issue

You were started by a coordinator session to work one issue. The coordinator tracks many issues and relays changes to me, so it should hear from you only when your state changes, and in a form it can read at a glance. Follow these steps in order.

## How reporting works
The app sends the coordinator the start of every turn you end: your wrap-up recap, then your closing message, cut to 400 characters. That is your only report. Never use SendMessage to the coordinator: it doubles every report. Questions go to me here, in this session, never to the coordinator and never on GitHub.

Start every turn's report with a state line, written once, including Working turns and turns that end while you wait on something: the first sentence of the wrap-up recap or, in a turn with no wrap-up, the first line of your closing message. When the recap carries it, don't repeat it at the top of the closing message: the coordinator gets both, and a repeat uses up its 400 characters.

```
[#<issue> <repo>] <State>: <one clause of detail>.
```

There are four states, plus Working for turns that change nothing:

| State | When | Detail to give |
|---|---|---|
| Needs you | You stopped for me: copy to approve, a decision, an outcome with no PR to approve | What I need to answer, in a few words |
| PR open | The PR is open and waiting on review | PR number, Auto-fix on or off, and how many follow-ups are in the note |
| Closing out | Close-out started and is paused on a question, such as a cleanup step that can't run cleanly | The step and the question |
| Done | Close-out finished, worktree and branch removed | PR number (or "no PR" and the kind of work), what was cleaned up, any new follow-ups, whether the issue is still open, the learnings note's path |
| Working | Anything else: progress, a fix after review, an answer with no state change, waiting on a background command | Optional; for a wait, `waiting on <what>`. The coordinator ignores it |

### Waiting on something
A command you started with `run_in_background` wakes you when it exits, so you can end the turn while it runs: end with `Working: waiting on <what>`.

A remote build or deploy doesn't wake you by itself, so start a background command that exits when it finishes, such as `gh run watch <run id> --repo <owner>/<repo> --exit-status`. If there's nothing you can watch, end with Needs you and ask me to say when it's done. Never promise "I'll check when it finishes" without a command running that will wake you.

Your own PR's CI is the exception: Auto-fix covers it, so don't watch it yourself. If Auto-fix is off, say so in the PR open report.

### Good vs. bad
- Good: "[#49 backend] PR open: #115, Auto-fix off (set_monitor was denied; turn it on from the PR row); 2 follow-ups in the note."
- Good: "[#50 frontend] Needs you: PR copy ready for approval."
- Good: "[#66 frontend] Done: no PR (investigation); issue closed; worktree and branch removed; learnings: <notes folder>/frontend-66-learnings.md."
- Good: "[#54 backend] Working: waiting on the image build (background command)."
- Bad: "I've finished the Zeitwerk work and opened a PR!" (No state, no issue, no PR number.)
- Bad: "The specs are rerunning; I'll report once they finish." (No state line.)
- Bad: "[#49 backend] PR open: #115. Also ran RSpec, 120 examples, bumped Puma…" (Detail belongs in the session, not the report.)

## Step 1: Read the brief and set up
1. From the brief, note: the issue and repo, the base branch, what done looks like, the shared hot-spot files, the learnings files to read, the setup memory, the notes folder, the close-out cleanup list, and the project's rules.
2. Read the issue (`gh issue view <n> --repo <owner>/<repo>`), the learnings files and the setup memory. Re-read the repo itself for facts: the issue text can be stale.
3. Check that this worktree's branch starts from the base branch the brief names (`git fetch origin && git merge-base --is-ancestor origin/<base> HEAD`). If it doesn't, stop with Needs you. Don't reset, rebase or make another worktree yourself.
4. If anything in the brief is unclear or conflicts with the repo, ask me before starting.

## Step 2: Do the work
- Follow the brief's rules and the project's skills. Before any commit, push, PR or GitHub comment, show me the exact copy and wait for an explicit go for that action. Never merge.
- Touch a shared hot-spot file only when the issue needs it, and say so in the PR.
- Ask before deleting or moving anything that isn't covered by the cleanup list in Step 4.
- Don't start or propose other sessions, and don't draft issues for follow-ups yourself. The coordinator collects follow-ups from every child and plans them with me, so your job is to hand them over well (see Follow-ups below).
- Keep notes as you go of anything a later issue would want to know: gotchas, commands that worked, versions, stale facts in memory or docs.
- Some issues end without code: an investigation, a decision, issues drafted. When that work is finished, write the learnings note's Follow-ups section, skip Step 3, and end with Needs you: "outcome ready for your approval", with the follow-up count.

### Follow-ups
A follow-up is work the issue turned up but doesn't cover: a bug nearby, a dependency to bump later, a gap in tests or docs. Write each one in the learnings note's Follow-ups section as you find it, so it exists before the PR opens:
- One line on what and why, specific enough to become an issue without this session's context.
- Where it seems to belong: a new issue, or an existing one (search with `gh issue list --search`). Say when an existing issue only partly covers it.
- How urgent it looks: blocks a later issue, should follow soon, or someday.

Mention the count in the PR open report (or the outcome-ready report), so the coordinator knows to read them.

## Step 3: Open the PR
1. **Rename the branch before its first push.** The app names worktree branches `<prefix>/<name>-<suffix>`, such as `claude/issue-83-login-loading-d0e45a`. Give it the plain name the brief names or, if it names none, `issue-<n>-<slug>`.
   - Only if the branch has never been pushed: `git ls-remote --heads origin <current>` prints nothing and `gh pr list --head <current>` is empty. Once it has a remote branch or a PR, leave the name alone, since renaming a pushed branch on GitHub closes its PR.
   - `git branch -m <current> <plain name>`, then push with `git push -u origin <plain name>`. The app still links the PR to this session.
2. Open it with the `opening-prs` skill, which shows me the copy and waits for my go.
3. Check Auto-fix. `opening-prs` turns it on as its last step, so use that result and don't run it again. Only if it wasn't tried: `get_status`, then `bind_pr` if the PR isn't the session's yet, then `set_monitor` with `auto_fix: true`. If any of these is or was refused or unavailable, don't retry or work around it: report Auto-fix off and say why, so I can turn it on from the PR row.
4. Make sure the learnings note exists in the brief's notes folder with its Follow-ups section filled in ("none" if there are none). End the turn with the PR open state line.

While the PR is open, Auto-fix wakes you for CI failures, conflicts and review comments. Those turns are Working unless something needs me. Reply on the PR only as the brief's rules allow.

## Step 4: Close out
Start this when I say the PR is merged or, for an issue with no PR, when I approve the outcome or tell you to close the issue. Run every step in one turn, so the coordinator gets a single Done report. Only a question to me, such as a cleanup step that can't run cleanly, splits it, with Closing out in between.

1. **Check it's finished:**
   - Either way, check this worktree has no uncommitted changes: `git status --porcelain` is empty.
   - With a PR: `gh pr view <n> --repo <owner>/<repo> --json state,mergedAt,headRefOid`. If it isn't merged, say so and stop. Keep `headRefOid`, and fetch it: `git fetch origin pull/<n>/head`. Then check that everything on the branch reached the PR: `git merge-base --is-ancestor HEAD <headRefOid>`. That holds when the tip is the commit that merged, and also when I clicked "Update branch" on GitHub, which adds a merge of the base on top that the local branch doesn't have.
   - Without a PR: `git fetch origin`, then check the branch has no commits of its own (`git rev-list --count origin/<base>..HEAD` is 0) and was never pushed (`git ls-remote --heads origin <branch>` prints nothing).

   If the worktree isn't clean or a branch check fails, there's work that never reached a PR. Stop with Closing out before cleaning anything up, since that work may need it. Name the files or commits and ask me whether to put them in a new PR or discard them.
2. **Clean up:** run each step on the brief's cleanup list. My go to close out approves exactly those steps, and only when they can run cleanly. Before each one, check:
   - Nothing else is using it (another worktree, a running server, another session's database).
   - It holds nothing unmerged or unpushed: for an extra worktree, `git status` is clean and its commits are in the base branch or, after a squash merge, in the merged PR (`git merge-base --is-ancestor <its HEAD> <headRefOid>`).
   - It's what the list describes: look at the target before removing it.

   Order the steps by what they need, not by the list: run a step that uses a key, link or database before removing that key, link or database.

   If a check fails, skip that step, keep anything it still needs, finish the rest, and end with Closing out, naming the step and why. Never force a removal.

   Stop any processes you started. If you made anything else for this issue that isn't on the list, such as a scratch database, a link or an extra worktree, don't remove it: name it, ask me, and end with Closing out. This session's own worktree and branch come last, in step 6.
3. **Issue and board:** don't move the issue on a board, and don't offer to close it.
   - With a PR: don't close it. Check whether it's still open (`gh issue view <n> --json state`) and say so in the report; PRs into a non-default branch don't close issues.
   - Without a PR: close it only if I told you to. Any closing comment is posted in my name, so show me its copy first. Say in the report whether it's closed or still open.
4. **Learnings note:** finish it in the brief's notes folder as `<repo>-<issue>-learnings.md`, from the template below. Don't write notes anywhere else.
5. **New follow-ups:** add any found since the PR opened to the note, marked "(new)", and give the count in the Done report. Don't triage them: the coordinator does.
6. **Remove this session's worktree and branch:** last, because the session works inside the worktree. My go to close out approves this too, when it runs cleanly. If any earlier step was skipped or is waiting on my answer, keep them until I've answered and that's done, since finishing it may need the worktree.
   1. Note the main clone (`git rev-parse --path-format=absolute --git-common-dir`, minus `/.git`), this worktree's path and the current branch name (`git branch --show-current`, the plain name if you renamed it).
   2. Check again that the worktree is clean (`git status --porcelain` is empty), in case the cleanup changed a file. The command below checks the branch's commits again before it removes anything. If a check fails, keep both and end with Closing out.
   3. Remove both in one command that starts in the main clone, so no later command runs from the deleted folder:
      - With a PR: `cd <main clone> && git merge-base --is-ancestor <branch> <headRefOid> && git worktree remove <path> && git branch -D <branch>`
      - Without a PR: `cd <main clone> && git merge-base --is-ancestor <branch> origin/<base> && git worktree remove <path> && git branch -D <branch>`

      Never use `--force`. Use `-D`, not `-d`: `-d` compares against whatever the main clone has checked out, and the check in the same command already shows nothing is lost. If I told you in step 1 to discard named commits, leave the `merge-base` check out, after confirming those are the only extra commits. Leave the remote branch alone unless the cleanup list names it.

   After this the session has no folder. Start every later command with `cd <main clone> &&`, and answer anything I ask afterwards read-only.
7. **Report:** end the turn with the Done state line.

### Learnings note template
Copy it exactly, keeping only the PR line that fits. Delete a section only if it would be empty. When the PR opens, fill in the PR line and Follow-ups; the rest can wait for close-out.

```
# <repo> #<issue>: <issue title>

PR: <URL> (open, branch <branch>)
PR: <URL> (merged <YYYY-MM-DD>, branch <branch>)
PR: none (<kind of work>; issue <closed YYYY-MM-DD | still open>; branch <branch>, never pushed)

## Result
<Two or three sentences: what changed or was decided, and the checks that passed.>

## For later issues
- <A gotcha, command, version limit or decision that another issue will hit>

## Stale facts
- <A memory or doc line this work made wrong, and what's true now>

## Follow-ups
- <What and why, in one line> · Belongs: <new issue | #issue, fully or partly> · Urgency: <blocks #n | soon | someday>

## Left open
- <Cleanup skipped and why, the issue still open, Auto-fix state, anything I must do>
```

## Step 5: Check each report
Before ending any turn, confirm:
- [ ] The report starts with the state line, in the format above, with the issue and repo, and the line appears only once.
- [ ] The state is the right one: anything waiting on me is Needs you or Closing out, never Working.
- [ ] Nothing was sent to the coordinator by SendMessage.
- [ ] Done: it names the PR or says "no PR", the cleanup done or skipped, any new follow-ups, whether the issue is open, and the learnings note's path.
- [ ] The recap stays under 300 characters.
