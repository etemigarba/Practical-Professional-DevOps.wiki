# FAQ

**Do I need permission to use this?**
No. MIT, Copyright (c) 2026 Prof. Etemi Joshua Garba, with an explicit clause
that no permission is required to adopt, edit, refactor, redistribute or teach
from it — commercially or otherwise. You do not need to write and ask.

**Do I need an AWS account to learn from this?**
No. Everything through Part 4 runs locally. `npm ci && npm test` needs only
Node. Parts 2 and 3 need Docker and a free GitHub account. Only Part 5 needs
AWS, and `docs/cost.md` tells you what it costs before you start.

**Why no Supertest?**
The deck's slide 11 claims zero test dependencies, and that claim should be
true rather than aspirational. `node:test` plus `fetch` plus `listen(0)` does
everything Supertest would here. See `docs/adr/0004`.

**Why only four runtime dependencies?**
Every dependency is code you did not write, running with your privileges, from
a registry you do not control. `docs/adr/0002` lists what was rejected and what
those rejections cost — roughly 300 lines we now maintain ourselves.

**Why is `pg` not installed?**
So a clean clone runs `npm test` with nothing else present. The Postgres driver
is written and its SQL contract is tested through an injected pool. Install
`pg` and it works unchanged. `docs/adr/0003`.

**Why is the `engines` floor 22.12 when the deck says 24?**
Node 22 is still an LTS line and is what many students have. `.nvmrc` and the
Dockerfile still pin 24.7.0, so the build is on 24 while the floor is 22.
`docs/adr/0008`.

**The code differs from a slide. Which is right?**
The code, and the difference is documented. `docs/slide-to-code-map.md` lists
every deviation with its slide number — including **nine defects** in printed
listings that only appear when you run them.

**Can I use this for my own course?**
Yes, without asking. Fork it, cut what you do not need, rebrand it. If you want
to cite it, `CITATION.cff` is there.

**Why `af-south-1`?**
Nearest AWS region to Abuja: lower latency from West Africa and NDPA-friendly
data residency. `us-east-1` is cheaper. Residency is a design decision, not a
default — and pricing your own region is an exercise in `docs/cost.md`.

**Why is there no Terraform?**
Deliberate scope. The course teaches what each AWS call does before wrapping it
in a tool that hides it. Converting `infra/` to Terraform or CDK is the first
suggested step in `docs/thirty-day-path.md` § *After thirty days*.

**Is the rate limiter production-ready?**
No, and it says so. In process, per instance, resets on every deploy, and
permits a burst across a window boundary. It is a last-resort guard, not a
defence against a distributed attack. WAF is the answer when your threat model
includes one. `docs/adr/0006`.

**Why deploy by digest instead of a version tag?**
A tag is a mutable pointer; the same command on two days can fetch two
different images. `deploy.sh` refuses anything that is not `sha256:` + 64 hex.
`docs/adr/0007`.

**Does signed provenance mean the image is safe?**
No. It proves the pipeline built it. The 2026 Red Hat namespace compromise
shipped malware with a perfectly valid attestation.

**What if I find a bug?**
Open an issue — or a pull request with a test that fails without the fix. If it
is a defect in a printed slide, add it to the summary at the bottom of
`docs/slide-to-code-map.md`. That is a genuinely useful contribution.

**Is there a Markdown version of the deck?**
Ask. It has been produced for other courses in this series.

**Who maintains this?**
Prof. Etemi Joshua Garba, University of Abuja. It is an open educational
resource maintained alongside teaching, and `SECURITY.md` states response
targets that are honest rather than impressive.
