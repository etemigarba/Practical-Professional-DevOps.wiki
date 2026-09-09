# Rollback and incident response

Every deployment is a bet. Rollback is how you cap the loss when the bet is
wrong.

## The whole procedure

```bash
# from anywhere
gh workflow run ci-cd.yml -f digest="sha256:<the one that worked>"

# on the host, during an incident
/opt/app/rollback.sh                    # uses previous.digest
/opt/app/rollback.sh sha256:<digest>    # or a named one
```

## Why this works

- Images are immutable, so the previous digest is **byte-identical** to what
  worked.
- The deploy path is the same one CI uses, so it is exercised on every merge —
  not a special path that has never been run in anger.
- No rebuild is needed, so recovery does not depend on CI, npm or the registry
  being healthy.
- The health gate applies to the rollback too. A bad rollback stops before
  cutover.

`rollback.sh` calls `deploy.sh`. There is no second implementation to drift.

## The first ten minutes

| Time | Do |
|---|---|
| 0–2 | Acknowledge in the channel and name the severity. Silence makes three people investigate the same thing. |
| 2–4 | `tail /opt/app/deployments.log`. Did anything ship in the last hour? Roughly two thirds of incidents correlate with a recent change. |
| 4–6 | If a change is implicated, roll back. Restore first, diagnose after. |
| 6–10 | Watch the 5xx rate and p95 return to baseline **before** reading logs. Say the all-clear explicitly. |
| After | Blameless review. Every finding becomes a ticket with an owner. |

## Decide the trigger in advance

> Error rate above 2% for three minutes, **or** `UnHealthyHostCount >= 1` for
> two minutes.

"It looks bad" is a debate at 03:00. A threshold is a rule anyone on call can
apply without waking a second person to agree with them.

## What is running right now

```bash
cat /opt/app/current.digest
cat /opt/app/previous.digest
tail -5 /opt/app/deployments.log      # timestamp, digest, operator
docker ps --filter name=orderflow-api
```

One file on the host answers the question without querying an API, and gives
you the previous value to roll back to.

**A bug in the deck, fixed here.** Slide 54 rolls back by reading
`previous.digest`, but slide 52 only ever writes `current.digest` — so a
rollback would fail on any host that had not been hand-edited. `deploy.sh`
rotates the pointer before writing the new value.

## The one thing rollback cannot undo

**An irreversible migration.** A destructive schema change makes rollback
impossible: the old code cannot read the new shape.

Expand, migrate, contract:

1. **Expand** — add the new column, nullable. Deploy. Both versions work.
2. **Migrate** — backfill, and write to both. Deploy.
3. **Contract** — drop the old column, only once the previous release is no
   longer a rollback target.

Three deploys instead of one. Each is individually reversible. Anything else
means the rollback button is a lie during exactly the window you most need it.

## Rehearse it

A rollback nobody has run in six months is a hypothesis, not a capability.

- Roll back in staging on a schedule, and **time it**.
- Target under two minutes from decision to recovered. That is what the capstone
  assesses.
- If it is slower, the runbook is the ticket, not the person who was on call.

## Automate the trip-wire

A CloudWatch alarm on the 5xx rate can invoke the rollback workflow directly.
Mean time to recovery then becomes a machine's response time rather than a
human's — including at 03:00, which is when it matters.

Do this only once you have rehearsed the manual path enough to trust the
threshold. An automatic rollback with a badly chosen trigger is an outage
generator.
