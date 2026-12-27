# Changelog

Changes to the skills in this repo, newest first. Each PR adds its entry under the date it merges.

## 2026-12-27

### Added
- coordinating-issues: runs a coordinator session that starts one child session per issue, relays their reports and plans follow-ups.
- working-an-issue: guides a child session through one issue, from its brief to the PR, reports and cleanup.
- coordinating-issues, working-an-issue: test scenarios in each skill's `evals/` folder.

## 2026-12-06

### Added
- Repo: this changelog, a `CLAUDE.md` with how to change skills here, and a placeholder path in the README setup.

### Changed
- opening-prs: follow the shared PR template in `canikwe/.github` (Issue, What changed, Why, Testing), with breaking changes as a 🚨 Breaking line.
- opening-prs: check that a PR adds a changelog entry when the repo has a `CHANGELOG.md`.
- opening-prs, writing-issues: remove a personal name from the skill text.

## 2026-12-05

### Added
- writing-issues: drafts and creates GitHub issues, milestones and project items.
- opening-prs: drafts and opens regular PRs, and release PRs from `staging` into `main`.
