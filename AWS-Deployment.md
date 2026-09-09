# AWS deployment

Part 5. An instance with no inbound ports, no SSH keys, an enforced metadata
service, and a role instead of credentials.

> **Read [cost](https://github.com/uni-abuja/orderflow-api/blob/main/docs/cost.md) first**, and set a budget alarm before you launch anything.
> The full architecture is about **$58/month ≈ ₦90,000**.

## Order of operations

```
1  OIDC provider + deploy role      infra/iam/render.sh, then aws iam
2  ECR repository                   aws ecr create-repository
3  Security groups                  infra/ec2/security-groups.sh
4  Parameters in SSM                infra/ssm/put-parameters.sh
5  Instance profile + role          infra/iam/instance-role-permissions.json
6  Launch                           infra/ec2/run-instances.sh
7  ALB, target group, certificate   infra/alb/target-group.json
8  Alarms                           infra/alb/alarms.json
```

## The six launch flags that matter

| Flag | Why |
|---|---|
| `HttpTokens=required` | Enforces IMDSv2. IMDSv1 answers an unauthenticated GET, so any SSRF bug in the application can read the instance role's credentials. This one flag closes the most exploited EC2 attack chain there is. |
| `HttpPutResponseHopLimit=1` | Metadata cannot cross a second network hop, so a container on the host cannot reach it. |
| `--iam-instance-profile` | Rotating credentials from the metadata service. No AWS key ever exists on disk. |
| `Ebs={Encrypted=true}` | Encryption at rest on the root volume and every snapshot. Free, and awkward to retrofit without downtime. |
| `resolve:ssm` AMI alias | Always launches the current patched AL2023 AMI, not a hard-coded id that silently ages into an unpatched kernel. |
| `--tag-specifications` | `Key=Role` is what `ssm send-command` targets. Tags are infrastructure here, not labels. |

**AWS Security Hub control EC2.8** flags any instance still permitting IMDSv1.
Treat a finding there as a production incident, not a backlog item.

## A security group with no inbound rules

| Group | Direction | Rule |
|---|---|---|
| ALB | Inbound | 443 and 80 from `0.0.0.0/0` |
| Instance | Inbound | 3000 **from the ALB's group id**, not a CIDR |
| Instance | Outbound | 443, or VPC endpoints |
| — | Inbound | **No port 22. From anywhere. Ever.** |

Referencing the ALB's group id rather than an address range means the rule
stays correct when the balancer's addresses change.

No SSH means no key distribution, no bastion, no brute-force surface, and no
key on a stolen laptop. Access is Session Manager:

```bash
aws ssm start-session --target i-0abc... --region af-south-1
```

Every session is recorded by CloudTrail; keystrokes can stream to CloudWatch
Logs or S3. IAM decides who connects, so revoking someone is instant and
account-wide.

If someone insists on SSH, offer the SSM `ProxyCommand` — SSH over the session
channel, still with no open port.

## Bootstrapping

`scripts/bootstrap.sh` is the user-data. The instance must be able to rebuild
itself from it; anything configured by hand is lost when it terminates.

`set -Eeuo pipefail` on line 2 is not a style choice: without it, a failed
`dnf install` is ignored and the instance boots into a half-configured state
that only fails under load.

**Never bake secrets into user-data.** It is readable from the metadata service
by anything running on the host.

The progression to aim at: user-data → a Packer-built AMI → an auto-scaling
group. The destination is a machine nobody logs into.

## Deploying

```
deploy.sh sha256:<digest>
  candidate on 127.0.0.1:3001  →  /readyz gate  →  cutover  →  digest recorded
```

The candidate proves readiness on a private port before any user request
reaches it. `docker stop --timeout 45` exceeds the drain delay plus in-flight
work; the Docker default of 10 seconds would SIGKILL mid-request.

A failed deploy is not an outage. The live container is untouched until the
candidate has proved itself.

## Zero downtime, properly

One instance gives you fast deploys with a sub-second window. Two instances
behind an ALB give you deploys nobody notices:

```
both healthy → deregister A → A drains → swap A → re-register A
             → two consecutive health checks pass → repeat on B
```

`deregistration_delay.timeout_seconds` must exceed your longest request, or the
ALB kills connections the application was still serving.

## Runtime secrets

Stored once as `SecureString` under a customer-managed KMS key; fetched at
container start by the instance role; never persisted:

```bash
DATABASE_URL='postgres://...' ./infra/ssm/put-parameters.sh
```

`scripts/fetch_params.sh` validates each value before it reaches an env-file: a
newline, a leading `#`, or surrounding whitespace would corrupt the file
silently. It fails loudly and never echoes the value — that is how secrets
reach CloudWatch.

## Observability

| Pillar | Where |
|---|---|
| Logs | Container stdout via the awslogs driver; ALB access logs to S3; 30-day retention |
| Metrics | ALB `RequestCount`, `TargetResponseTime`, `HTTPCode_Target_5XX`; host CPU/memory/disk; app p95 and event-loop lag |
| Alarms | 5xx above 2% for 3 min → page; p95 above 800 ms for 10 min → notify; unhealthy target ≥ 1 → page |

**Alert on symptoms, not causes.** Page on "users are getting errors", not on
"CPU is at 80%". High CPU with happy users is not an incident. Every alarm
names a runbook and an owner — see `infra/alb/alarms.json`.
