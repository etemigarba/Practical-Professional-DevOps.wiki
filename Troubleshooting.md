# Troubleshooting

## Local

**`npm ci` fails on the lockfile.** Do not delete it. `npm ci` installs exactly
what is pinned; if it fails, `package.json` and the lockfile have diverged. Run
`npm install`, inspect the diff, and commit it.

**`EBADENGINE` warning.** Your Node is below 22.12 or at 25+. `nvm install`
uses `.nvmrc` (24.7.0).

**The process exits with 78 immediately.** That is the intended behaviour for
invalid configuration. Read the `fields` array in the JSON — it names the keys
that failed and deliberately never prints their values.

**`EADDRINUSE`.** Something already owns 3000. `PORT=3100 npm start`. Tests
never hit this because they use `listen(0)`.

**Tests pass locally and fail in CI.** Usually a real ordering or timing
dependency, not a CI quirk. Run `node --test --test-concurrency=1` to check for
shared state between suites.

## Container

**HEALTHCHECK always unhealthy.** The probe must be *inside* the image. This
repository puts it at `src/healthcheck.js` and calls
`CMD ["node", "src/healthcheck.js"]` — a root-level `healthcheck.js` is never
copied by the runtime stage. Check with `docker exec <id> ls src/`.

**`EACCES` writing to the filesystem.** `--read-only` is working. Add a
`--tmpfs` for the specific path rather than removing the flag.

**The container ignores `docker stop` and takes ten seconds.** `npm` is PID 1
and swallowing SIGTERM. Use `ENTRYPOINT ["node", "src/server.js"]` in exec
form, not `CMD npm start`.

**The build context is huge.** Run
`docker build --no-cache --progress=plain . 2>&1 | grep 'transferring context'`
and add whatever you find to `.dockerignore`.

**`--mount=type=secret` is not recognised.** You are on a pre-23 Docker without
BuildKit. `DOCKER_BUILDKIT=1 docker build ...`.

## Pipeline

**`Error: Credentials could not be loaded`.** The job is missing
`id-token: write`, or the trust policy's `sub` does not match. Print the claim
you are actually sending and compare it character by character with the policy:

```yaml
- run: echo "${{ github.repository }} / ${{ github.ref }} / production"
```

**`sts:AssumeRoleWithWebIdentity` is denied.** Almost always one of: `aud` not
constrained to `sts.amazonaws.com`; `sub` using the branch when the workflow
declares an environment; or the OIDC provider thumbprint missing from the
account.

**Trivy fails on something with no patch.** That is what `--ignore-unfixed` is
for. If you must ignore a *fixable* finding, `.trivyignore` requires an owner,
a ticket and an expiry date.

**`verify:pins` reports ERROR on every action.** You are rate limited.
`GITHUB_TOKEN=$(gh auth token) npm run verify:pins`. The script fails rather
than passing silently, which is deliberate.

**A pin mismatch after Dependabot.** Dependabot rewrites the SHA and the
comment together. If they disagree, someone hand-edited one of them.

## AWS

**Session Manager will not connect.** Check three things in order: the instance
role has `AmazonSSMManagedInstanceCore`; `amazon-ssm-agent` is running; and
outbound 443 (or the SSM VPC endpoints) is reachable. **Do not open port 22 to
work around it.**

**`ssm send-command` finds no targets.** It targets `tag:Role`. Confirm the
tag exists and matches `EC2_TARGET_TAG` exactly — tags are case-sensitive.

**The deploy job succeeds but nothing changed.** `ssm wait command-executed`
confirms the command *ran*, not that it worked. Read the invocation:

```bash
aws ssm get-command-invocation --command-id <id> --instance-id <id>
```

**The candidate never becomes ready.** `deploy.sh` removes it and leaves the
live container untouched — the service is still up. This is a failed deploy,
not an outage. `docker logs orderflow-new` if it still exists, or raise
`READY_ATTEMPTS` to watch it start.

**Sporadic 502s under normal load.** Node is closing keep-alive connections
before the ALB does. `server.keepAliveTimeout` must exceed the ALB idle timeout
(65s against a 60s default), and `headersTimeout` must exceed that.

**502s only during deploys.** The drain delay is too short, or
`deregistration_delay` is below your longest request. See the timeout table in
[Architecture](Architecture) — those numbers are a system, not six independent
preferences.

**Security Hub flags EC2.8.** The instance permits IMDSv1. Fix it in place:

```bash
aws ec2 modify-instance-metadata-options --instance-id i-0abc... \
  --http-tokens required --http-put-response-hop-limit 1
```

## Still stuck

Open an issue with the request id from the error response, the slide number if
this contradicts the deck, and what you expected. Security issues go privately
through `SECURITY.md`.
