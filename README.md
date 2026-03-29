# PR Review Agent

Automatically reviews pull requests using Claude AI. When a PR is opened or updated, the agent fetches the diff, sends it to `claude-opus-4-6` for analysis, and posts the review as a PR comment.

## Setup

### 1. Add the Anthropic API Key as a repository secret

1. Go to **Settings > Secrets and variables > Actions**
2. Click **New repository secret**
3. Name: `ANTHROPIC_API_KEY`
4. Value: your key from `console.anthropic.com/account/keys`

> **Note:** `GITHUB_TOKEN` is provided automatically by GitHub Actions — no setup needed.

### 2. Done

The workflow triggers automatically on `pull_request` events (opened, synchronize, reopened). No further configuration is required.

---

## How it works

1. A PR is opened or updated
2. The workflow checks out the PR code
3. `scripts/pr_review_agent.py` fetches the diff via the GitHub REST API
4. The diff is sent to `claude-opus-4-6` for analysis
5. The review is posted as a comment on the PR

---

## Security model

| Secret | Source | Scope |
|--------|--------|-------|
| `GITHUB_TOKEN` | Auto-injected by Actions runtime | Ephemeral; scoped to this repo; expires when the job ends |
| `ANTHROPIC_API_KEY` | Repository secret | Never logged; passed only as an environment variable |

- The workflow uses **minimum permissions**: `contents: read` and `pull-requests: write`
- Secrets are passed as environment variables — never as CLI arguments (which appear in process listings)
- GitHub automatically masks registered secret values in Actions logs
- PRs from **forks** cannot access repository secrets (GitHub blocks this by design); fork PR support would require `pull_request_target` with additional sandboxing

---

## Local testing

```bash
export GITHUB_TOKEN="ghp_..."
export ANTHROPIC_API_KEY="sk-ant-..."
export PR_NUMBER=1
export REPO_FULL_NAME="khangtoh/pr-review-agent"
export PR_HEAD_SHA="abc123"
export PR_BASE_SHA="def456"
export PR_TITLE="My test PR"
export PR_BODY="Test description"

pip install -r requirements.txt
python scripts/pr_review_agent.py
```

---

## Secret rotation

To rotate `ANTHROPIC_API_KEY`:
1. Generate a new key at `console.anthropic.com/account/keys`
2. Update the secret at **Settings > Secrets and variables > Actions**
3. Delete the old key from the Anthropic console

The new secret takes effect on the next workflow run — no downtime.
