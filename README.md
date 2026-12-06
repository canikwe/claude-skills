# claude-skills

My user-level [Claude Code skills](https://docs.claude.com/en/docs/claude-code/skills).

| Skill | What it does |
| --- | --- |
| [opening-prs](opening-prs/SKILL.md) | Drafts and opens GitHub pull requests, including release PRs from staging into main |
| [writing-issues](writing-issues/SKILL.md) | Drafts and creates GitHub issues, milestones and project items |

## Setup

`~/.claude/skills` is a symlink to this repo, so edits are live as soon as they're saved:

```bash
git clone https://github.com/canikwe/claude-skills.git ~/Development/code/claude-skills
ln -s ~/Development/code/claude-skills ~/.claude/skills
```

The `.gitignore` is an allowlist. A new skill folder stays private until it gets a `!/<name>/` line there.
