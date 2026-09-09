# orderflow-api wiki

The companion repository to **Practical, Professional DevOps**, a 64-slide
course by **Prof. Etemi Joshua Garba** (University of Abuja, 2026).

One repository, one commit, one automated path from a laptop to a running
production instance — with **no long-lived cloud credentials anywhere in the
chain**.

---

## Start here

| If you are… | Read |
|---|---|
| New to all of this | [Prerequisites](Prerequisites) then [Getting Started](Getting-Started) |
| Running it locally | [Local Development](Local-Development) |
| Working through Part 2 | [Container Security](Container-Security) |
| Working through Part 4 | [Pipeline Security](Pipeline-Security) |
| Working through Part 5 | [AWS Deployment](AWS-Deployment) |
| On call | [Rollback and Incident Response](Rollback-and-Incident-Response) |
| Preparing for assessment | [Capstone](Capstone) |
| Stuck | [Troubleshooting](Troubleshooting) then [FAQ](FAQ) |

## The shape of it

```
Developer → GitHub → Actions CI → Amazon ECR → AWS STS → Systems Manager → EC2 + ALB
```

Seven hops. Each one is a control point where something can be verified, signed
or refused. Three rails run underneath all of them: **identity**, **integrity**
and **observability**. See [Architecture](Architecture).

## The one-minute version

```bash
git clone https://github.com/uni-abuja/orderflow-api.git
cd orderflow-api
npm ci --ignore-scripts
npm test        # 72 tests, no AWS account, no database, no Docker
npm start
```

## Course structure

Three tiers run in parallel through the same codebase — **Absolute Beginners**,
**Intermediate**, **Advanced** (Frontend / Logic / Backend tracks) — converging
on a capstone that integrates all three. Assessment weighting is **20/20/20/40**.

## Licence

MIT, **Copyright (c) 2026 Prof. Etemi Joshua Garba**. No permission is required
to adopt, edit, refactor or teach from this codebase. You do not need to write
and ask.
