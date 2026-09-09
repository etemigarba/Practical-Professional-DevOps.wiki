# Capstone

Build and defend a complete delivery pipeline for a service of **your own
design**. Not this one — the point is to prove the pattern transfers.

## Three tracks

**Frontend** — a status dashboard consuming `/healthz`, `/readyz` and
`/metrics`; deployment history showing digest, commit, operator and timestamp;
WCAG 2.2 AA and usable on a phone; served from the same container behind the
same load balancer.

**Logic** — health-gated cutover with exponential back-off and jitter; an
automatic rollback trigger on an error-rate threshold you define and justify;
an idempotent deploy script with a property-based test suite; and a written
analysis of the failure modes you chose **not** to handle.

**Backend** — an OIDC trust policy scoped to exactly one repository and one
environment; a multi-stage image under 150 MB with a passing Trivy gate; SBOM
plus signed provenance **verified before deployment**, not merely generated;
IMDSv2 enforced, zero inbound ports, secrets from Parameter Store.

## Marks

| Marks | Deliverable |
|---:|---|
| 30 | **Working pipeline** — a merge to `main` reaches production unattended, but for the approval gate. Demonstrated live. |
| 25 | **Security posture** — scan report, SBOM, provenance, IAM policies, and a written threat model of the pipeline itself. |
| 20 | **Reliability** — a live zero-downtime deploy, plus a **timed** rollback under two minutes. |
| 15 | **Documentation** — README, runbook, architecture diagram, an ADR per major choice. |
| 10 | **Viva** — defend one design decision you would make differently at ten times the traffic. |

Course-wide weighting: **20/20/20/40** — beginner lab, intermediate lab,
advanced track, capstone.

## The viva question

> *Name one decision in your build that you would make differently at ten times
> the traffic, and explain what changes and what does not.*

No correct answer; many wrong ones. A wrong answer names something that would
not actually change, or changes something without knowing what it costs.

Good material to think about beforehand: the in-process rate limiter (ADR 0006
says exactly why it breaks at scale), a single instance, the fixed drain delay,
the in-memory database driver, `least_outstanding_requests` versus round robin.

## Preparing

1. Read `docs/adr/`. Eight decisions, each with a **stated cost**. Your ADRs
   should look like these — a decision without a cost is a preference.
2. Run the rollback and time it. Then do it again while someone talks to you.
3. Write your threat model **before** you write your workflow. The six routes
   in `Pipeline-Security` are a starting list, not a complete one.
4. Delete your long-lived AWS keys. If it still works, you understood Part 4.

## What loses marks

- A pipeline that works but has `permissions: write-all`. It holds production
  credentials; it is assessed as production code.
- A rollback that has never been run. That is a hypothesis, not a deliverable.
- Documentation that describes what the code does. Describe **why**, and what
  it cost.
- A dependency added without a reason. Every one is code you did not write,
  running with your privileges.

## What gains them

A documented decision *not* to do something. "We did not add a WAF because our
threat model does not include volumetric attacks, and here is what would change
that" is worth more than adding one without a reason.
