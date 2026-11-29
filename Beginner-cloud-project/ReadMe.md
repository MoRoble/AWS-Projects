## Arday Beginner Cloud Project ☁️

A production-style web platform on AWS, built phase by phase: first by hand in the console, then fully in **Terraform**, and finally shipped by a **GitHub Actions → ECS Fargate** pipeline.

> Built as a self-directed, competency-driven engineering project, progressing from foundational console builds to automated, production-style Infrastructure as Code. Region: **eu-north-1 (Stockholm)** · Domain: **arday.cloud**

![Architecture overview](diagrams/arday-overview-arch.svg)

### Why I built this

- **Structured capability progression:** every phase is benchmarked against progressive cloud engineering standards. I built each layer, assessed it for production gaps, and refactored wherever a weakness showed up (*build → assess → refine*).
- **Skills across the DevOps toolchain:** networking, IAM and encryption, load balancing, containers, databases, observability, IaC and CI/CD, end to end on one platform rather than isolated tutorials.
- **Interview preparation:** each section ends with the interview questions it taught me to answer, with answers tied to what I actually built and broken.
- **A practical path for junior engineers:** shows what each tool does, how the layers connect, and the real troubleshooting moments you hit along the way (like *"why can't my ECS task pull the image?"* moments).

### What it does
- Serves a Flask web app on **arday.cloud** (EC2 Auto Scaling) and **app.arday.cloud** (ECS Fargate) behind one HTTPS Application Load Balancer
- Serves static assets from a private S3 bucket through **CloudFront** on **cdn.arday.cloud**
- Stores data in a private, encrypted **RDS PostgreSQL** database; credentials never live in code
- Monitors itself with **CloudWatch** dashboards, alarms and email alerts, and keeps spend under a **$20/month budget**
- Deploys every push to `main` automatically, with **no stored AWS keys** (GitHub OIDC)

### Tech stack
| Area | Services / tools |
|---|---|
| Networking | VPC (3 AZs, public / app / DB subnets), IGW, NAT gateway, S3 gateway endpoint, NACLs |
| Edge & DNS | Route 53, ACM (eu-north-1 + us-east-1), CloudFront + OAC, WAF |
| Compute | ALB, EC2 Auto Scaling (2–6), ECS Fargate, ECR, Docker |
| Data | RDS PostgreSQL 16, Secrets Manager, SSM Parameter Store |
| Security | IAM roles, least-privilege policies, KMS customer-managed key, security groups |
| Ops | CloudWatch Logs / Metrics / Dashboard / Alarms, SNS, AWS Budgets |
| Delivery | Terraform, GitHub Actions, OIDC |

### Repository structure
```
app/              Flask app, Dockerfile, tests
infrastructure/   Terraform root module (flat *.tf files per concern) + modules/
.github/workflows CI/CD pipeline (ecs-deploy.yml)
diagrams/         Architecture diagrams (.drawio sources in src/)
```

---

### Phase 1 · Networking
![Network](diagrams/arday-Network-model.svg)

- VPC `10.0.0.0/16` across **3 Availability Zones**, with three subnet tiers: public, private app, private DB
- One NAT gateway for outbound traffic from private subnets; an S3 gateway endpoint keeps S3 traffic inside AWS
- **Why:** nothing except the load balancer is reachable from the internet

**🎤 Interview questions**

<details><summary>Why put the app in private subnets, and how does it still reach the internet?</summary>

Only the ALB needs to be public, so nothing else gets a public IP: that shrinks the attack surface. Private instances and tasks go outbound through a NAT gateway in a public subnet (for OS updates and image pulls). S3 traffic uses a free gateway endpoint so it never leaves AWS.
</details>

<details><summary>NAT gateway or VPC endpoints?</summary>

- **NAT:** simple, and covers everything outbound. It costs about $32/month plus per-GB charges, and the traffic goes out to the internet.
- **Endpoints:** keep traffic private. Gateway endpoints (S3, DynamoDB) are free; interface endpoints (ECR, Logs, Secrets Manager) cost about $7/month each per AZ.
- I use a **mix**: one NAT plus the free S3 gateway endpoint. In production with strict egress rules, interface endpoints could replace the NAT.
</details>

### Phase 2 · Security: security groups, IAM & encryption
![Security groups](diagrams/arday-Security-Group.svg)
![IAM & encryption](docs/diagrams/03-iam-encryption.png)

- Security groups chained `alb-sg → ec2-app-sg / ecs-tasks-sg → rds-sg`: each tier only accepts traffic from the tier in front of it
- Separate IAM roles per workload (EC2, ECS task execution, GitHub deploy); no access keys
- One **KMS customer-managed key** (rotation on) encrypts RDS, EBS, S3 and the DB secret

**🎤 Interview questions**

<details><summary>Security group vs NACL?</summary>

- **SGs:** stateful, instance or ENI level, allow rules only, and can reference other SGs. That lets me chain `alb-sg → app-sg → rds-sg`.
- **NACLs:** stateless, subnet level, allow and deny rules evaluated in number order, so return ports must be opened too. I use SGs for precise access and NACLs as a coarse backstop.
</details>

<details><summary>How do workloads get AWS permissions without access keys?</summary>

IAM roles hand out temporary credentials: an instance profile for EC2, task and execution roles for ECS, and GitHub OIDC for the pipeline. Nothing long-lived is stored, so nothing can leak.
</details>

### Phase 3 · Compute & load balancing / Phase 5 · CDN & DNS
![Request flow](diagrams/arday-Request-flow.svg)

1. Route 53 resolves `arday.cloud`, `app.arday.cloud`, `cdn.arday.cloud`
2. **ALB :443** (ACM cert) routes by host header: default → EC2 Auto Scaling, `app.*` → ECS Fargate
3. `cdn.*` → WAF → CloudFront → private S3 (Origin Access Control)

- **Why one ALB?** Host-header routing serves both apps, which saves about $18/month on a second ALB
- **Why two certificates?** The ALB needs a regional cert; CloudFront only accepts **us-east-1**

**🎤 Interview questions**

<details><summary>How does one ALB serve two different apps?</summary>

Listener rules on :443 match the Host header: `app.arday.cloud` forwards to the ECS target group (IP targets), and the default rule forwards to the EC2 Auto Scaling target group (instance targets). One ALB instead of two saves about $18/month.
</details>

<details><summary>Why are there two ACM certificates?</summary>

ACM certs are regional. The ALB needs one in its own region (eu-north-1). CloudFront only accepts certs from **us-east-1**, so the CDN needs a second one, created via a provider alias in Terraform.
</details>

### Phase 4 · Data
![Data tier](diagrams/arday-data-tier.svg)

- RDS PostgreSQL 16 in private DB subnets, encrypted with the CMK and not publicly accessible
- The master password is **created and rotated by RDS in Secrets Manager**; connection details are in SSM
- The DB subnet group spans 3 AZs, so the database is Multi-AZ ready

**🎤 Interview questions**

<details><summary>How are the database credentials handled?</summary>

RDS creates and rotates the master password in Secrets Manager (`manage_master_user_password`), encrypted with my KMS key. Apps read it at runtime through IAM permissions. It is never in code, tfvars or state as plain text.
</details>

<details><summary>Secrets Manager vs SSM Parameter Store?</summary>

Secrets Manager has built-in rotation and cross-account sharing, and costs $0.40 per secret per month. Parameter Store is free for standard parameters and suits non-secret config. I keep the password in Secrets Manager and the endpoint, port and name in SSM.
</details>

### Phase 6 · Observability & cost
![Observability](docs/diagrams/06-observability.png)

- App logs → CloudWatch Logs (CloudWatch agent on EC2, `awslogs` on ECS)
- Dashboard covering CPU, ALB requests / 5XX and RDS connections / storage
- CPU alarm → SNS email; target tracking scales the ASG at 50% CPU
- AWS Budget: $20/month, with alerts at 80% and 100%

**🎤 Interview questions**

<details><summary>Metrics, logs and alarms: how did you wire them?</summary>

- **Logs:** the CloudWatch agent (EC2) and the `awslogs` driver (ECS) send app logs to CloudWatch Logs.
- **Metrics:** EC2, ALB and RDS publish metrics automatically.
- **Dashboard:** one view of them all.
- **Alarm:** CPU → SNS → email. Target tracking scales the ASG at 50% CPU.
- **Budget:** alerts at 80% and 100% of $20.
</details>

<details><summary>What would you alarm on next?</summary>

User-facing symptoms rather than only causes:

- ALB 5XX rate
- unhealthy host count
- target response time (p95)
- RDS free storage
- ECS running tasks below desired
</details>

### Phase 7 · CI/CD
![CI/CD](diagrams/arday-ci-cd.svg)

`git push` → **pytest** → GitHub **OIDC** → temporary AWS credentials → Docker image to **ECR** (`:<git-sha>`) → new **task definition revision** → **rolling deploy** with circuit-breaker rollback.
Terraform owns the infrastructure; the pipeline owns the task-definition revisions (`ignore_changes`).

**🎤 Interview questions**

<details><summary>How does GitHub Actions deploy without stored AWS keys?</summary>

1. The workflow requests an OIDC token from GitHub.
2. AWS STS checks it against the IAM OIDC provider, and the role's trust policy checks `sub = repo:<org>/<repo>:ref:refs/heads/main`.
3. STS returns temporary credentials that expire within an hour. Only that repo and branch can assume the role.
</details>

<details><summary>What is a task definition revision, and how does rollback work?</summary>

Every pipeline run registers a new revision (`family:N+1`) pointing at the image tagged with the git SHA, then updates the service. ECS rolls tasks over. If new tasks fail their health checks, the deployment circuit breaker rolls back to the last good revision. Terraform ignores the `task_definition` changes so it doesn't fight the pipeline.
</details>

---

### Run it yourself
```bash
cd infrastructure
terraform init
terraform plan -out tfplan
terraform apply tfplan
```
Deploy an app change: edit `app/`, then `git push origin main`.
Tear down: `terraform destroy` (the NAT gateway, ALB and RDS cost money while running).

### Deep-dives

| Topic | What it adds |
| --- | --- |
| Coming up ... |
| [🛡️ AWS WAF on arday.cloud](waf/README.md) | Layer-7 firewall on the ALB: managed rules + rate limit, attack tests, logs, alarm, Terraform |

### What I'd improve next
- Redirect HTTP :80 → 443 and use a newer TLS policy on the ALB
- More alarms (ALB 5XX, unhealthy hosts, RDS storage) and ECS Container Insights
- Immutable ECR tags + scan on push; scope the deploy role's ECS permissions to specific ARNs
- Connect the ECS tasks to RDS (security group rule, task role, secrets)
- Production DB settings: backups 7+ days, deletion protection, Multi-AZ
- Deep-dive to some of the phases (e.g., golden AMIs, step scaling, and path-based ALB routing)

### Credits & acknowledgements
- **W.J. Pearce**: this project started from his *Ultimate Beginner Cloud Project* challenge. Thank you for putting it out there; I took it as the base and kept extending it. ([W.J. Substack page](https://substack.com/@wjpearce))
- **Competency-driven approach**: Rather than treating each phase as a one-off tutorial, I structured the project around progressive cloud engineering measures clear capability benchmarks for each layer, testing my implementation against them, and refactoring wherever a gap showed up. That loop of *build → assess → refine* became a milestone in its own right.
- **My classmate(s) at UEL**: many of the hardest problems (NAT vs endpoints, OIDC trust, ECS networking) were solved in discussion with them. Thank you for the debates and the debugging sessions.

The original challenge belongs to its author. The extensions, the Terraform, the capability mapping and the diagrams in this repo are my own work.

### Conclusion
This project took me from clicking through the console to describing a complete, secure, observable and automatically deployed platform as code. The key lessons were network isolation by design, least privilege through roles (not keys), encrypting everything with one managed key, and letting a pipeline (not a person) ship changes.
