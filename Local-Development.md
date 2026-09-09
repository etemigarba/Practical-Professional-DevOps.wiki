# Local development

## The plain loop

```bash
npm run dev      # node --watch, restarts on save
```

Configuration comes from `.env` if present, otherwise from defaults. Copy the
example and edit:

```bash
cp .env.example .env
```

The default `DATABASE_URL=memory://orders` runs an in-process store, so there
is nothing to install and nothing to clean up between runs.

## With Docker

```bash
docker build -t orderflow-api:local .
./scripts/run-hardened.sh orderflow-api:local
```

`run-hardened.sh` applies the same flag set that production uses: non-root,
read-only filesystem, all capabilities dropped, `no-new-privileges`, pids and
memory limits, and a loopback port binding. A permission error must surface on
your laptop, not on EC2.

Note `-p 127.0.0.1:3000:3000`, not `-p 3000:3000`. The short form publishes on
`0.0.0.0` and can bypass a host firewall through Docker's NAT rules.

## With Compose (adds Postgres)

```bash
docker compose up --build
docker compose down -v      # -v also removes the pgdata volume
```

`app`/`app` is obviously a local value. Production credentials come from
Parameter Store at run time and are never in a compose file.

`depends_on` uses `condition: service_healthy`. Plain `depends_on` only waits
for the container to *start*; this waits for Postgres to actually accept
connections.

## Running against a real Postgres

`pg` is deliberately not a dependency (see `docs/adr/0003`):

```bash
npm install pg
docker compose up -d db
DATABASE_URL=postgres://app:app@localhost:5432/app npm start
```

The DDL is in `docs/testing.md`.

## The gates, before you push

```bash
npm run lint
npm test
npm run shell:check
npm run audit:ci
```

CI runs the identical commands. A hook you can skip with `--no-verify` is a
suggestion; the same check in the pipeline is a control.

Optional pre-commit hook:

```bash
cat > .git/hooks/pre-commit <<'HOOK'
#!/usr/bin/env bash
set -e
gitleaks protect --staged --redact || exit 1
npm run lint
HOOK
chmod +x .git/hooks/pre-commit
```

`gitleaks protect --staged` blocks a credential **before** a commit object
exists — the only stage at which removal is genuinely free.

## Useful one-liners

```bash
# what the build context actually contains
docker build --no-cache --progress=plain . 2>&1 | grep 'transferring context'

# watch a single request through the logs
npm start | grep --line-buffered my-trace-001

# coverage table only
npm test 2>&1 | sed -n '/start of coverage/,/end of coverage/p'

# confirm every action pin still matches its tag
GITHUB_TOKEN=$(gh auth token) npm run verify:pins
```

## Common local surprises

**`EADDRINUSE`** — something already owns 3000. `PORT=3100 npm start`. The
tests never hit this because they use `listen(0)`.

**Config exits with 78** — that is the intended behaviour. Read the `fields`
array in the JSON: it names the keys that failed, and deliberately never prints
their values.

**`npm ci` complains about the lockfile** — do not delete it. `npm ci` installs
exactly what is pinned; if that fails, the lockfile and `package.json` have
diverged and the fix is `npm install` followed by committing the result.
