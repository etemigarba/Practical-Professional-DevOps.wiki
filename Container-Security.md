# Container security

Part 2 of the course. The Dockerfile hardens the image; the run flags harden
the running container. You need both.

## The image

Two stages. Only the second one ships.

```
stage 1 (build)     install → lint → test → prune --omit=dev
stage 2 (runtime)   node_modules + src + package.json, and nothing else
```

The gate lives **inside** the artefact: code that fails lint or tests cannot
produce an image at all. That is a different claim from "CI runs tests next to
the build", and a stronger one.

| Line in the Dockerfile | Why it is there |
|---|---|
| `ARG NODE_VERSION=24.7.0` | Pinned, and agrees with `.nvmrc` and `engines` |
| `COPY package.json package-lock.json ./` before `COPY . .` | An edit to `src/` must not invalidate the dependency layer |
| `--mount=type=cache,target=/root/.npm` | Fast rebuilds with no npm cache left inside the image |
| `npm ci --ignore-scripts` | Lockfile only, and no install-time script execution |
| `npm run lint && npm test && npm prune --omit=dev` | The gate, then the shrink — in that order |
| `--chown=node:node` on every `COPY` | Files land owned by `node`, so the filesystem can stay read-only |
| `USER node` | Not UID 0. Combine root with a container-escape CVE and you have the host |
| `HEALTHCHECK --start-period=20s` | Failures during boot do not count against the retry budget |
| `ENTRYPOINT ["node", "src/server.js"]` | Exec form: `node` is PID 1 and receives SIGTERM. Shell form forks and swallows it |

**A bug in the deck, fixed here.** Slide 23 writes `CMD node healthcheck.js`,
but its runtime stage copies only `node_modules` and `src` — a root-level file
would never be in the image, and every container would report unhealthy. The
probe lives at `src/healthcheck.js`.

## The build context

`.dockerignore` is a security control, not a speed tweak. Everything not
excluded is uploaded to the build daemon and can reach a layer.

**Excluding `.git` is not optional.** A repository's history contains every
secret ever committed and later removed. Copying `.git` into an image
republishes all of them to anyone who can pull it.

Verify rather than assume:

```bash
docker build --no-cache --progress=plain . 2>&1 | grep 'transferring context'
```

If that number is large, something you did not intend is in it.

## The run flags

In `scripts/lib.sh` as the `HARDENING` array:

| Flag | Stops |
|---|---|
| `--user 1000:1000` | Running as root even if the image says otherwise |
| `--read-only` + `--tmpfs /tmp` | A dropped webshell having anywhere to land |
| `--cap-drop=ALL` | `NET_RAW`, `SYS_ADMIN` and the rest of the escape toolkit |
| `--security-opt no-new-privileges:true` | The setuid escalation path, entirely |
| `--pids-limit 256` | A fork bomb reaching the host |
| `--memory 512m --cpus 1.0` | A leak becoming an instance outage instead of a container restart |
| `-p 127.0.0.1:3000:3000` | Publishing on `0.0.0.0` and bypassing the host firewall via NAT |

**Another deck bug, fixed here.** Slide 26 prints these with `# comment` text
*after* a `\` line continuation. That does not parse — the comment swallows the
continuation and the rest of the command is discarded. Comments go above the
array.

**Never mount `/var/run/docker.sock` into a container.** It is equivalent to
giving away root on the host.

## Tags lie, digests do not

A tag is a mutable pointer; a digest is the SHA-256 of the manifest and names
exactly one artefact, forever.

```bash
docker buildx imagetools inspect node:24-bookworm-slim --format '{{.Manifest.Digest}}'
```

`scripts/deploy.sh` **refuses** anything that is not `sha256:` + 64 hex
characters. See `docs/adr/0007`.

## Scanning

```bash
trivy image --exit-code 1 --severity HIGH,CRITICAL --ignore-unfixed \
  --scanners vuln,secret,misconfig orderflow-api:local
```

- `--ignore-unfixed` keeps the gate credible. Failing on a CVE with no
  available patch teaches the team to add blanket ignores.
- **Scan by digest**, not by tag — otherwise you scan one image and deploy
  another.
- Every `.trivyignore` entry needs an owner, a ticket and an expiry. Permanent
  exceptions are how a policy quietly becomes fiction.
- An image clean at build time is not clean four weeks later. Re-scan deployed
  digests on a schedule.

## SBOM, provenance and signatures

BuildKit emits both attestations inline during the push
(`provenance: mode=max`, `sbom: true`), then `cosign sign --yes` signs
keylessly — the identity is the workflow itself, not a key anyone holds.

Verify before promoting:

```bash
cosign verify "$ECR/orderflow-api@sha256:..." \
  --certificate-identity-regexp '^https://github.com/uni-abuja/orderflow-api/' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

**The caveat that matters:** provenance proves the pipeline built it. It does
not prove the code was safe. The 2026 Red Hat namespace compromise shipped
malware with a perfectly valid attestation.
