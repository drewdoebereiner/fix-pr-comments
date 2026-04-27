# fix-pr-comments

A Claude Code skill that finds all open PRs with review comments, fixes every flagged issue, pushes the changes, and replies to each thread with the fixing commit.

## What it does

Scans open PRs for unresolved review comments and `CHANGES_REQUESTED` verdicts. For each PR, it checks out the branch, reads all reviewer feedback (with special handling for CodeRabbit's "Prompt for AI Agents" block), confirms each issue still exists in current code, fixes it, pushes, and replies to the comment thread with the commit SHA. Resolves threads via the GitHub GraphQL API when possible.

## Installation

```bash
cp -r fix-pr-comments ~/.claude/skills/
```

Then invoke it in Claude Code with `/fix-pr-comments`.

## Usage

```
/fix-pr-comments
```

Run from inside the repo. The skill processes all open PRs with pending feedback sequentially and stops cleanly on dirty working trees, diverged branches, or ambiguous changes.

## Requirements

- `gh` CLI authenticated to GitHub
- `jq` available in PATH
- `upstream` git remote pointing to your org repo
- Working tree must be clean before running

## License

MIT
