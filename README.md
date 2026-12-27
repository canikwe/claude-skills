# claude-skills

My user-level [Claude Code skills](https://docs.claude.com/en/docs/claude-code/skills).

| Skill | What it does |
| --- | --- |
| [coordinating-issues](coordinating-issues/SKILL.md) | Runs a coordinator session that starts one child session per issue, relays their reports and plans follow-ups |
| [opening-prs](opening-prs/SKILL.md) | Drafts and opens GitHub pull requests, including release PRs from staging into main |
| [working-an-issue](working-an-issue/SKILL.md) | Guides a child session through one issue, from its brief to the PR, reports and cleanup |
| [writing-issues](writing-issues/SKILL.md) | Drafts and creates GitHub issues, milestones and project items |

## Setup

`~/.claude/skills` is a symlink to this repo, so edits are live as soon as they're saved:

```bash
git clone https://github.com/canikwe/claude-skills.git <clone-dir>
ln -s "$(cd <clone-dir> && pwd)" ~/.claude/skills
```

The `.gitignore` is an allowlist. A new skill folder stays private until it gets a `!/<name>/` line there.
