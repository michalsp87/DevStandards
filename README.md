# DevStandards

Shared standards for my repositories.

## Contents

| Path | Purpose |
| --- | --- |
| `shared/agents/common.md` | Common rules for AI agents. Synced to `docs/agents/common.md`. |
| `shared/github/labeler.yml` | PR labeler rules. Synced to `.github/labeler.yml`. |
| `shared/github/dependabot.yml` | Base Dependabot config. Synced to `.github/dependabot.yml`. |
| `.github/workflows/labeler.yml` | Reusable PR labeler workflow. |
| `.github/workflows/codeql.yml` | Reusable CodeQL workflow. |
| `.github/workflows/sync.yml` | Opens PRs with shared files in target repos. |
| `.github/sync.yml` | Which files go to which repos. |

## Using in a repo

`AGENTS.md`:

```markdown
# AGENTS Guidelines for This Repository

Follow the shared rules in @docs/agents/common.md.

<project-specific rules>
```

`CLAUDE.md`:

```markdown
@AGENTS.md
```

`.github/workflows/labeler.yml`:

```yaml
name: PR Labeler
on:
  pull_request:
    types: [opened, synchronize, reopened]
permissions:
  contents: read
  pull-requests: write
jobs:
  label:
    uses: michalsp87/DevStandards/.github/workflows/labeler.yml@main
```

`.github/workflows/codeql.yml`:

```yaml
name: CodeQL
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  schedule:
    - cron: '30 3 * * 1'
  workflow_dispatch:
permissions:
  security-events: write
  packages: read
  actions: read
  contents: read
jobs:
  analyze:
    uses: michalsp87/DevStandards/.github/workflows/codeql.yml@main
    with:
      languages: '["csharp", "actions", "javascript-typescript"]'
```

## Sync setup

1. Create a fine-grained PAT with **Contents** and **Pull requests** read/write on the target repos.
2. Save it as the `GH_PAT` secret in this repo.
3. List target repos in `.github/sync.yml`.
