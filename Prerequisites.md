# Prerequisites

## To install, lint, test and run

| Tool | Version | Check |
|---|---|---|
| Node.js | 22.12+ or 24.x | `node -v` |
| npm | 10+ | `npm -v` |
| git | 2.40+ | `git --version` |

**That is the whole list.** No AWS account, no API key, no database process,
no Docker daemon, no network access after `npm ci`. This is deliberate: a
project that needs credentials before it will start is a project most students
never start.

`.nvmrc` pins **24.7.0**. With `nvm`:

```bash
nvm install && nvm use
```

The `engines` floor is 22.12 rather than 24 so that students on the previous
LTS line are not blocked — the reasoning is in `docs/adr/0008`.

## To follow Part 2 (Containerise)

| Tool | Version | Note |
|---|---|---|
| Docker Engine | 24+ | BuildKit is the default builder from 23, so `--mount=type=secret` needs no opt-in |
| Docker Compose | v2 | `docker compose`, not `docker-compose` |

## To follow Part 3 (Source control)

| Tool | Note |
|---|---|
| GitHub CLI 2.40+ | Optional. Rulesets can be set in the web UI instead |
| An SSH key | For signing commits — `ssh-keygen -t ed25519` |

## To follow Part 5 (Deploy)

| Tool | Note |
|---|---|
| AWS CLI v2 | `aws --version` must say `aws-cli/2.x` |
| Session Manager plugin | For `aws ssm start-session`. There is no SSH |
| An AWS account | Costs about **$58/month ≈ ₦90,000** for the full architecture — see [cost](https://github.com/uni-abuja/orderflow-api/blob/main/docs/cost.md). Read that page **before** you launch anything |

Set a budget alarm before your first `run-instances`. An alert at 80% of
expected spend turns a shock bill into a Tuesday email.

## Knowledge assumed

- JavaScript to the level of `async`/`await` and modules.
- A shell: `cd`, pipes, environment variables.
- Git: branch, commit, push, pull request.

Not assumed, and taught in the course: Docker, GitHub Actions, IAM, OIDC, TLS
termination, or anything about AWS.

## Verifying you are ready

```bash
node -v && npm -v && git --version
git clone https://github.com/uni-abuja/orderflow-api.git
cd orderflow-api && npm ci --ignore-scripts && npm test
```

72 tests should pass in a few seconds. If they do, you have everything you need
for Part 1.
