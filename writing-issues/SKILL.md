---
name: writing-issues
description: Chine's procedure for drafting and creating GitHub issues. Use whenever asked to write, create, rewrite, or plan issues, milestones, or project items.
---

# Writing issues

Follow these steps in order. Don't skip or reorder them.

## Step 1: Gather context
1. Read the repo's open issues and milestones (`gh issue list`, `gh api repos/{owner}/{repo}/milestones`) so you don't duplicate one and can link dependencies.
2. If the work is unclear, ask me before drafting. Don't guess at scope.

## Step 2: Draft each issue from this template
Copy the template exactly. Delete the `Depends on` line and the italic note if they don't apply. Don't add, rename, or reorder sections.

```
**Depends on:** #<n>

*<Optional: one sentence on why this is optional or what the caveat is.>*

## Summary
<One or two plain sentences: what's wrong or missing, and what done looks like.>

## Acceptance criteria
- [ ] When <trigger or situation>, <observable result>.
- [ ] When <failure or edge case>, <observable result>.

## Dev notes
- <Implementation hint or open decision>
- <Tests to add or update>
- Owner: <a step only Chine can do>
```

Title: short and plain, naming the outcome, e.g. "Set up Vercel with PR preview deploys".

Good summary: "PRs have no live preview, so changes can only be reviewed after they deploy. Every PR should get its own preview URL."

### Acceptance criteria: good vs. bad
- Good: "When new commits are pushed to a PR, its preview updates to the latest commit." (A person can observe and test this.)
- Bad: "Configure Vercel's GitHub integration for previews." (This is a task, not a behavior. It belongs in Dev notes.)
- Bad: "Previews work well." (This can't be tested.)

## Step 3: Check each issue
Check your own work before I see it. For every issue, confirm each of these and fix any that fail:
- [ ] The summary is one or two plain sentences, with no "As a…" phrasing.
- [ ] Every acceptance criterion describes something observable, starts with "When", and contains no implementation details.
- [ ] At least one criterion covers a failure or edge case.
- [ ] Every fact matches the repo: file names, versions, commands, config and current behavior. Check them in the code; don't recall them from memory.
- [ ] Anything only I can do appears in Dev notes as "Owner:".
- [ ] Nothing promises work that isn't planned.
- [ ] Plain language, with no filler or hype.

## Step 4: Check the batch (two or more related issues)
Reread all the issues together and fix any of these:
- [ ] **Dependencies:** each "Depends on" points to the right issue, and nothing depends on work that comes later.
- [ ] **Coverage:** no two issues cover the same work, and no work falls between them.
- [ ] **Consistency:** the same names, versions and terms are used throughout. One issue shouldn't say "Node 22" while another says "Node 26".
- [ ] **No conflicts:** no acceptance criterion contradicts one in another issue.
- [ ] **Order:** the issues are listed in the order they'll be worked on.

Then tell me what you fixed in Steps 3 and 4, briefly, before showing the issues.

## Step 5: Show me the copy
Only show issues that have passed Steps 3 and 4. Show the title and full body for each issue. Stop and wait for my OK. Never create or edit an issue without it.

## Step 6: Create the issue
```
gh issue create --repo <owner>/<repo> --title "<title>" --body-file <file> --assignee canikwe --label <label> --milestone "<milestone>"
```
Then report the issue number and URL.
