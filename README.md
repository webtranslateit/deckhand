# deckhand

The shared workflow that runs **rebase-deckhand[bot]**, the async coding agent, in this organization's repositories. It works on an issue or PR when the owner's login mentions `@claude`, or when the night queue labels an issue `in-progress`. It ends at a pushed branch: it never merges, publishes gems or deploys.

The repository is public so public repositories can call it. It holds no secrets: each calling repository supplies its own.

## Using it

`.github/workflows/claude.yml` in a repository of this organization:

```yaml
name: Claude
on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]
  pull_request_review:
    types: [submitted]
  issues:
    types: [labeled]

permissions: {}

jobs:
  agent:
    uses: webtranslateit/deckhand/.github/workflows/agent.yml@main
    secrets: inherit
    permissions:
      contents: write
      pull-requests: write
      issues: write
      id-token: write
      actions: read
      packages: read
```

Private repositories run on the organization's agent runner (a Mac mini); public ones on GitHub-hosted runners. The inputs (`setup`, `allowed_tools`, `siblings`, `gem_credential`) are described at the top of the workflow.

`agent.yml` is the same in Trackberry/deckhand, webtranslateit/deckhand and Rebase-Capital/deckhand (a reusable workflow reaches self-hosted runners and inherited secrets only within its own organization): change all three together.
