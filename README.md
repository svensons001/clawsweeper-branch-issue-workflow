# Clawsweeper Branch Issue Workflow

Reusable GitHub Actions workflow that creates one human-triage issue when a new branch is created in the calling repository.

## Use from a repository

Add a caller workflow such as `.github/workflows/branch-issue.yml`:

```yaml
name: Track new branches

on:
  push:
    branches:
      - '**'

permissions:
  contents: read
  issues: write

jobs:
  track:
    if: github.event.created == true
    uses: svensons001/clawsweeper-branch-issue-workflow/.github/workflows/branch-issue.yml@main
    permissions:
      contents: read
      issues: write
```

The reusable workflow creates an issue in the caller repository, deduplicated by branch marker. It does not add labels, assign Copilot, or modify code. Review and apply `copilot-ready` manually if desired.

## Security

The caller's `GITHUB_TOKEN` is used with only `contents: read` and `issues: write`. Branch names are treated as data and URL-encoded for links. The workflow is intended for branch-creation `push` events; subsequent pushes do not create more issues.

## Licensing

MIT License - Copyright (c) 2026 Sven Hotzkow
