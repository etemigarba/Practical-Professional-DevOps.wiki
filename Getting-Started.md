# Getting started

## 1 · Clone and verify

```bash
git clone https://github.com/uni-abuja/orderflow-api.git
cd orderflow-api
npm ci --ignore-scripts
```

`--ignore-scripts` blocks install-time script execution. That is the exact
vector the Shai-Hulud npm worms used, and it is not an optional flourish — it
is the first control in the course.

```bash
npm run lint     # zero warnings
npm test         # 72 tests, ~2 seconds
```

## 2 · Run it

```bash
npm start
```

```
{"level":"info","time":...,"service":"orderflow-api","env":"development","port":3000,"driver":"memory","msg":"listening"}
```

One line, one event, valid JSON. That is not decoration: CloudWatch Logs
Insights can filter a JSON field and cannot reliably filter your prose.

## 3 · Talk to it

```bash
curl -s localhost:3000/healthz            # {"status":"ok"}
curl -s localhost:3000/readyz             # {"status":"ready"}
curl -s localhost:3000/metrics | head

curl -s -X POST localhost:3000/api/orders \
  -H 'content-type: application/json' \
  -d '{"amountNGN": 45000}'
```

## 4 · Break it deliberately

Understanding comes faster from the failures than from the successes.

**Refuse to start on bad configuration:**

```bash
PORT=80 npm start; echo "exit: $?"     # exit: 78 (EX_CONFIG)
```

Port 80 is privileged and a non-root container cannot bind it. The schema
enforces the floor, so the mistake surfaces here rather than as a crash loop on
EC2.

**Never leak a stack trace:**

```bash
curl -s localhost:3000/api/orders/nonsense
```

You get a code and a `requestId`. You do not get a file path, a library
version, or anything else useful to someone probing you.

**Reject an order above the limit:**

```bash
curl -s -X POST localhost:3000/api/orders \
  -H 'content-type: application/json' \
  -d '{"amountNGN": 25000000}'         # 422
```

**Trace one request end to end:**

```bash
curl -s -D- localhost:3000/healthz -H 'x-request-id: my-trace-001' | head -20
```

The same id appears in the response header, in the error body, and on every log
line for that request. This is how a user's support ticket becomes a log query
in under a minute.

**Watch it shut down gracefully:**

```bash
npm start &
sleep 1
kill -TERM %1      # readiness flips to 503, then the drain delay, then exit 0
```

## 5 · Read the code in this order

1. `src/config.js` — nothing else runs if this fails
2. `src/app.js` — the whole request pipeline on one screen
3. `src/middleware/errors.js` — the fail-safe contract
4. `src/shutdown.js` — the step everyone omits
5. `test/http/error-handling.test.js` — the guarantees, stated as assertions

## Next

[Local Development](Local-Development) for the Docker and Postgres loop, or
[Architecture](Architecture) for the seven hops.
