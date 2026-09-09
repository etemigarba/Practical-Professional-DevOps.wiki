# Architecture

Seven hops, each a control point. Three rails underneath all of them.

```
Developer ─▶ GitHub ─▶ Actions CI ─▶ Amazon ECR ─▶ AWS STS ─▶ Systems Manager ─▶ EC2 + ALB
   signed     ruleset    lint·test     pushed by     OIDC,      Run Command       container
   commit     review     audit·scan     digest      1h creds    by tag            swapped

Identity        OIDC federation · IAM roles · no static keys · IMDSv2 enforced
Integrity       lockfile pinning · SHA-pinned actions · SBOM · provenance · cosign
Observability   structured JSON logs · CloudWatch metrics · alarms · CloudTrail audit
```

The rails apply at **every** hop. They are not a final gate bolted on before
release.

## The application shape

```
request
  → helmet()                security headers the ALB will not add for you
  → requestId()             honoured if well formed, generated otherwise
  → metrics.middleware()    counts and times, by route and status
  → express.json({100kb})   cap the body before parsing it
  → rateLimit()             last-resort flood guard
  → routes                  /healthz /readyz /metrics /api/orders
  → notFoundHandler()       an unmatched path is an error, not an empty 200
  → errorHandler(logger)    the only place a status is chosen
```

Order matters. The body cap and the rate limiter sit **before** the routes,
because the cheapest request to reject is one you never parsed.

## Why app.js and server.js are separate

`app.js` exports `createApp()` and binds no port. `server.js` is the only file
that calls `listen()`. Consequences:

- Tests call `listen(0)`; the OS assigns a free port, so suites run in parallel
  and never collide on 3000.
- Signals, keep-alive timeouts and the database lifecycle live in one place.
- Nothing is a module-level singleton, so every dependency can be substituted —
  which is why all 72 tests run offline and deterministically.

## The shutdown sequence

```
SIGTERM
  ├─ draining = true          /readyz answers 503 immediately
  ├─ wait DRAIN_DELAY_MS      15s — two ALB health-check intervals
  ├─ server.close()           no new connections; in-flight ones finish
  ├─ db.end()                 pool drained
  └─ exit 0                   a clean code, so nothing logs a crash

  (a 30s unref'd timer forces exit 1 if any of that hangs)
```

The drain delay is the step everyone omits, and it is the one that causes 502s
during rolling deploys. Without the pause the balancer is still routing
requests when the socket closes.

## The deployment sequence

```
deploy.sh sha256:<digest>
  ├─ assert the argument is a digest, never a tag
  ├─ ecr login, docker pull by digest
  ├─ run candidate on 127.0.0.1:3001 with the hardening flag set
  ├─ poll /readyz up to 30 times           ← the gate
  │    └─ never ready?  remove candidate, exit 1, live container untouched
  ├─ rename live → old, docker stop --timeout 45
  ├─ rename candidate → live
  ├─ rotate current.digest → previous.digest, write the new one
  └─ append to deployments.log, prune old images
```

A failed deploy is **not** an outage: the live container is never touched until
the candidate has proved itself.

## Why the timeouts are what they are

| Setting | Value | Must be… |
|---|---|---|
| ALB idle timeout | 60s | the baseline everything else is set around |
| `server.keepAliveTimeout` | 65s | **above** the ALB, or Node closes first and you get 502s |
| `server.headersTimeout` | 66s | above `keepAliveTimeout` |
| Health check interval | 10s | small enough that two fit inside the drain delay |
| `DRAIN_DELAY_MS` | 15s | above two health-check intervals |
| `deregistration_delay` | 30s | above the longest in-flight request |
| `docker stop --timeout` | 45s | above the drain delay **plus** in-flight work |
| Shutdown hard stop | 30s | the backstop; reaching it means something is wrong |

Change one and check the rest. These numbers are a system, not six independent
preferences.
