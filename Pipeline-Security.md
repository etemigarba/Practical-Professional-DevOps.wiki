# Pipeline security

Part 4. The pipeline holds the keys to production, so it is hardened with the
same rigour as the application.

## The header is a security boundary

```yaml
permissions: {}          # deny everything; grant per job
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

`permissions: {}` is the single cheapest blast-radius reduction available. The
default `GITHUB_TOKEN` is generous; `verify` needs `contents: read` and nothing
more, and so that is all it gets.

**Never `pull_request_target`.** It runs workflow code from the base branch,
with write permissions and access to secrets, while checking out a fork's code.
It is the trigger behind several 2025–26 CI compromises.

## Pin everything

Every action is a full 40-character commit SHA with the version in a comment:

```yaml
- uses: actions/checkout@08c6903cd8c0fde910a37f88322edcfb5dd907a8 # v5.0.0
```

Datadog's 2026 research found **71% of organisations pin nothing**. A tag is a
pointer somebody else controls: `@v4` can be repointed by a maintainer, or by
whoever compromises their account, and it propagates instantly.

Also pin `runs-on: ubuntu-24.04`, never `ubuntu-latest`. Latest is not a
version.

Verify the pins:

```bash
GITHUB_TOKEN=$(gh auth token) npm run verify:pins
```

The script **fails** on a rate limit rather than reporting "not resolvable" as
a pass. A gate that goes green when it could not check is a decoration.

And check the SHA is genuinely upstream — an imposter commit can be pushed to a
fork and referenced:

```bash
gh api "repos/actions/checkout/compare/main...<sha>" --jq .status
```

## OIDC: deleting the access key forever

```
1  workflow starts               job requests id-token: write
2  GitHub mints a JWT            sub = repo:owner/name:environment:production
3  AWS STS validates             against the OIDC provider and the trust policy
4  temporary credentials         one hour, scoped to one role
5  job uses them, they expire    nothing to rotate, nothing to leak
```

The trust policy does the real work:

- **`StringEquals`, never `StringLike`, on `sub`.** A wildcard lets a fork's
  pull request assume the role.
- **Bind to the environment, not the branch.** `environment:production` also
  carries the human approval gate; a branch condition does not.
- **Constrain `aud`.** Without it, a token minted for another audience can be
  replayed against your role.
- **Name the resources.** `"Resource": "*"` turns a deploy role into an
  account-wide role.

Files: `infra/iam/github-oidc-trust-policy.json`,
`infra/iam/deploy-role-permissions.json`.

## The six routes in, and what closes each

| Route | Closed by |
|---|---|
| Script injection via `${{ }}` | Untrusted values pass through `env:` and are referenced as quoted shell variables — never interpolated into `run:` |
| `pull_request_target` + checkout | Not used at all |
| Mutable action references | Full SHA pins, verified by script |
| Over-permissioned `GITHUB_TOKEN` | `permissions: {}` then least privilege per job |
| Secrets echoed into logs | No `set -x`; secrets reach steps via `env:`; `fetch_params.sh` will not echo a value even in an error |
| Artefact and cache poisoning | No fork artefacts consumed; cache keys scoped to the ref |

## Also

- `persist-credentials: false` on every checkout. Otherwise a token is left in
  `.git/config` where any later step — or a malicious dependency — can read it.
- `timeout-minutes` on every job. A hung job holds a runner, and its
  credentials, indefinitely.
- `--ignore-scripts` in CI as well as in the image build.

## Keeping it fast

A pipeline slower than a coffee break gets bypassed. Target: **under 10
minutes** from merge to production, including the approval gate.

- Cache dependencies and layers (`cache: npm`, `cache-from: type=gha`).
- Run independent jobs in parallel.
- Fail fast on the cheapest check: lint before test, test before build.
- Scope filters so a docs-only change does not rebuild an image.
- Measure it. Beyond that, developers start batching changes — and large
  batches are exactly what makes a rollback hard.

## What GitHub is adding

The 2026 Actions roadmap adds a `dependencies:` block that locks direct **and
transitive** action SHAs — a lockfile for workflows. Until it ships, SHA
pinning plus reviewed Dependabot updates is the strongest control available.
