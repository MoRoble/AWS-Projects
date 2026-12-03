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

### Phase 1: Networking
A **VPC** is your own private network inside AWS. Nothing can get into it, or out of it, unless you build the path. The real control isn't a firewall rule but the **route table**. A subnet is "public" only because its route table sends `0.0.0.0/0` to an Internet Gateway. Take that route away and the subnet is private: there is simply no road in from the internet, however the firewalls are set.

Private workloads still need to get *out* (OS patches, container images, logs). That is the job of a **NAT gateway**, which allows outbound connections only, or of **VPC endpoints**, which reach AWS services without touching the internet at all. Most "my instance or task can't start" problems in later phases come back to this layer: *is there a network path?*
![Network](diagrams/arday-Network-model.svg)

- VPC `10.0.0.0/16` across **3 Availability Zones**, with three subnet tiers: public, private app, private DB
- One NAT gateway for outbound traffic from private subnets; an S3 gateway endpoint keeps S3 traffic inside AWS
- **Why:** nothing except the load balancer is reachable from the internet
**Capabilities demonstrated**
This phase demonstrates practical cloud networking and secure routing: designing the VPC address space, segmenting three subnet tiers across three Availability Zones, and configuring route tables so each tier is strictly public or private.

It also builds toward resilient, cost-efficient architecture. Spreading subnets across three AZs establishes multi-AZ resilience, while routing S3 traffic through a free Gateway Endpoint keeps it off the paid NAT Gateway as a deliberate cost optimisation. **Gap to close next:** run an endpoints-vs-NAT cost comparison with real traffic numbers to quantify the exact break-even point.

**🎤 Interview questions**

<details><summary>Why put the app in private subnets, and how does it still reach the internet?</summary>

Only the ALB needs to be public, so nothing else gets a public IP: that shrinks the attack surface. Private instances and tasks go outbound through a NAT gateway in a public subnet (for OS updates and image pulls). S3 traffic uses a free gateway endpoint so it never leaves AWS.
</details>

<details><summary>NAT gateway or VPC endpoints?</summary>

- **NAT:** simple, and covers everything outbound. It costs about $32/month plus per-GB charges, and the traffic goes out to the internet.
- **Endpoints:** keep traffic private. Gateway endpoints (S3, DynamoDB) are free; interface endpoints (ECR, Logs, Secrets Manager) cost about $7/month each per AZ.
- I use a **mix**: one NAT plus the free S3 gateway endpoint. In production with strict egress rules, interface endpoints could replace the NAT.
</details>

### Phase 2: Security: security groups, IAM & encryption
Security on AWS is layered, and each layer answers a different question:

- **Route tables:** can traffic get here at all?
- **NACLs:** is this subnet accepting it?
- **Security groups:** is *this* source allowed to call *this* resource on *this* port?
- **IAM:** once inside, what is this workload allowed to do?
- **KMS:** if someone gets the data anyway, can they read it?

The point of layering is that one mistake doesn't collapse the whole design. A security group is stateful (replies are allowed automatically) and can reference another security group instead of an IP range. That lets you write rules as relationships, such as "only the load balancer may call the app", rather than lists of addresses that change.
![Security groups](diagrams/arday-Security-Group.svg)
![IAM & encryption](docs/diagrams/03-iam-encryption.png)

- Security groups chained `alb-sg → ec2-app-sg / ecs-tasks-sg → rds-sg`: each tier only accepts traffic from the tier in front of it
- Separate IAM roles per workload (EC2, ECS task execution, GitHub deploy); no access keys
- One **KMS customer-managed key** (rotation on) encrypts RDS, EBS, S3 and the DB secret
**What this phase proves**
This phase puts core cloud security guardrails into practice: IAM, encryption, and least-privilege network access. I chained security groups so each tier trusts only the one directly in front of it, assigned every workload its own IAM role instead of static keys, and encrypted RDS, EBS, S3, and secrets using a single customer-managed KMS key.

Together, those controls establish genuine defence in depth for data protection route tables, NACLs, security groups, IAM, and KMS each mitigate a different failure mode. **Gap to close next:** replace SSH access with AWS Systems Manager (SSM) Session Manager and remove port 22 entirely.

**🎤 Interview questions**

<details><summary>Security group vs NACL?</summary>

- **SGs:** stateful, instance or ENI level, allow rules only, and can reference other SGs. That lets me chain `alb-sg → app-sg → rds-sg`.
- **NACLs:** stateless, subnet level, allow and deny rules evaluated in number order, so return ports must be opened too. I use SGs for precise access and NACLs as a coarse backstop.
</details>

<details><summary>How do workloads get AWS permissions without access keys?</summary>

IAM roles hand out temporary credentials: an instance profile for EC2, task and execution roles for ECS, and GitHub OIDC for the pipeline. Nothing long-lived is stored, so nothing can leak.
</details>

### Phase 3: Compute & load balancing 
A single server is a single point of failure. An **Auto Scaling group** keeps a desired number of identical instances running, built from one **launch template**, spread across Availability Zones. If an instance fails a health check, the group replaces it without anyone logging in.

An **Application Load Balancer** sits in front of the group and is the only public entry point. It terminates HTTPS, checks target health, and sends each request to a healthy target. It works at layer 7, so it can also route by **host name or path**. That is how one ALB serves both the EC2 site (`arday.cloud`) and the Fargate app (`app.arday.cloud`).
![Request flow](diagrams/arday-Request-flow.svg)

1. Route 53 resolves `arday.cloud`, `app.arday.cloud`, `cdn.arday.cloud`
2. **ALB :443** (ACM cert) routes by host header: default → EC2 Auto Scaling, `app.*` → ECS Fargate
3. `cdn.*` → WAF → CloudFront → private S3 (Origin Access Control)

- **Why one ALB?** Host-header routing serves both apps, which saves about $18/month on a second ALB
- **Why two certificates?** The ALB needs a regional cert; CloudFront only accepts **us-east-1**
**What this phase proves**
Phase 3 demonstrates end-to-end compute configuration and operational resilience: building a launch template, an Auto Scaling Group (2–6 instances), and a health-checked Application Load Balancer. Running deliberate failure drills—stopping instances and watching the ASG self-heal—builds practical troubleshooting discipline and turns real failure behaviour into documented lessons learned.

**🎤 Interview questions**

<details><summary>How does one ALB serve two different apps?</summary>

Listener rules on :443 match the Host header: `app.arday.cloud` forwards to the ECS target group (IP targets), and the default rule forwards to the EC2 Auto Scaling target group (instance targets). One ALB instead of two saves about $18/month.
</details>

<details><summary>Why are there two ACM certificates?</summary>

ACM certs are regional. The ALB needs one in its own region (eu-north-1). CloudFront only accepts certs from **us-east-1**, so the CDN needs a second one, created via a provider alias in Terraform.
</details>

### Phase 4: Data
The database is the one tier that must never be reachable from the internet, and that is enforced by the **network path**, not just by a firewall rule. The DB subnets' route table only has the local VPC route: there is no route to the Internet Gateway (or out through a NAT). Even a wrongly opened security group would have no way for outside traffic to arrive. The security group then narrows things further: only the app tier's security group, only on port 5432.

Applications connect to **one endpoint**, a DNS name, never to an IP or a specific server. In a Multi-AZ setup AWS keeps a standby in another AZ and moves that DNS name to it during failover. The app doesn't change anything; it just reconnects. arday runs a single instance to save cost, but its subnet group already spans three AZs, so Multi-AZ is a one-line change.
![Data tier](diagrams/arday-data-tier.svg)

- RDS PostgreSQL 16 in private DB subnets, encrypted with the CMK and not publicly accessible
- The master password is **created and rotated by RDS in Secrets Manager**; connection details are in SSM
- The DB subnet group spans 3 AZs, so the database is Multi-AZ ready

**What this phase proves**
This phase builds the hands-on database, encryption, and secrets hygiene expected of a junior-to-mid-level Platform Engineer. The PostgreSQL instance sits inside private subnets with no internet route, is encrypted at rest with a customer-managed KMS key, and relies on RDS-managed credentials generated and rotated through Secrets Manager—so passwords never appear in code.

Configuring PostgreSQL roles and grants adds practical database administration on top of the AWS infrastructure layer. **Gap to close next:** enable Multi-AZ deployment, run a deliberate failover test, and document the actual recovery time.

**🎤 Interview questions**

<details><summary>How are the database credentials handled?</summary>

RDS creates and rotates the master password in Secrets Manager (`manage_master_user_password`), encrypted with my KMS key. Apps read it at runtime through IAM permissions. It is never in code, tfvars or state as plain text.
</details>

<details><summary>Secrets Manager vs SSM Parameter Store?</summary>

Secrets Manager has built-in rotation and cross-account sharing, and costs $0.40 per secret per month. Parameter Store is free for standard parameters and suits non-secret config. I keep the password in Secrets Manager and the endpoint, port and name in SSM.
</details>

### Phase 5: CDN & DNS
**DNS resolution** turns a name people can remember into an address a computer can connect to. Every request (a web page, an API call, a database hostname) starts with it. When DNS is wrong it rarely fails cleanly: requests time out, or quietly go to the wrong place.

Read a **fully qualified domain name** from right to left: `app.arday.cloud.`

| Part | Label |
| --- | --- |
| `.` | the root |
| `cloud` | the top-level domain |
| `arday` | my registered domain |
| `app` | a subdomain I control |

Your resolver asks the root servers who handles `.cloud`, asks the `.cloud` servers who is authoritative for `arday.cloud`, and gets back **Route 53's name servers**. Route 53 then answers with an **alias record** pointing at the ALB or CloudFront. Answers are cached for their TTL, which is why changes aren't always instant.

**CloudFront** then serves static files from edge locations close to the user, so the private S3 bucket is only ever read by CloudFront itself (Origin Access Control).
**What this phase proves**
Phase 5 moves into multi-component architectural design. DNS, two ACM certificates across separate regions, CloudFront, S3, and WAF all had to align cleanly, where a single misplaced record or wrong region broke the entire chain. Keeping the S3 bucket private behind Origin Access Control (OAC) and applying storage lifecycle rules reinforces both data protection and cost optimisation at the edge.

### Phase 6: Observability & cost
You can't fix what you can't see. **Metrics** tell you *something* is wrong (CPU at `90%`, `5XX` errors rising). **Logs** tell you *what* went wrong (the stack trace, the failing request). **Alarms** make sure a human finds out without staring at a dashboard. The goal is to hear about a problem from an alarm before you hear about it from a user.

Cost is an operational signal too. An idle NAT gateway or a forgotten load balancer is a bug that shows up on the bill instead of in the logs. That is why a **budget with alerts** belongs in this phase rather than being an afterthought.

![Observability](diagrams/arday-monitoring-cost.svg)

- App logs → CloudWatch Logs (CloudWatch agent on EC2, `awslogs` on ECS)
- Dashboard covering CPU, ALB requests / 5XX and RDS connections / storage
- CPU alarm → SNS email; target tracking scales the ASG at 50% CPU
- AWS Budget: $20/month, with alerts at 80% and 100%

**What this phase proves**
This phase builds the hands-on observability and troubleshooting habits expected of a junior-to-mid-level Platform Engineer: centralising logs from both EC2 and ECS, building a unified dashboard across EC2, ALB, and RDS, wiring a CPU threshold alarm to SNS, and using Logs Insights queries to diagnose real issues. Codifying those dashboards, alarms, and log groups in Terraform turns monitoring into reproducible observability as code.

**Gap to close next:** move from infrastructure-level alerting to user-impact reliability by defining an availability SLO (for example, `99.5%` non-`5XX` responses at the ALB) with an error-budget alarm, so alerts fire when users are actually affected rather than just when CPU spikes.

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

### Phase 7: CI/CD
Every release involves a trade-off: ship the new version quickly, but never take the site down, and be able to undo it fast. On ECS, a **service** keeps a desired number of **tasks** running. Each task is a running copy of a **task definition**: a versioned JSON spec of the image, CPU, memory, ports and environment. Deploying means registering a new revision (`arday-app:N+1`) and telling the service to use it.

The **deployment strategy** decides how the switch happens:

- **Rolling** replaces tasks a few at a time.
- **Blue/Green** starts a full new set, shifts traffic at the load balancer, and keeps the old set ready for instant rollback.
- **Canary / Linear** shift a small share of traffic first, then the rest.

arday uses **Rolling with the deployment circuit breaker**: no extra cost, and ECS rolls back automatically if new tasks fail their health checks. The pipeline that triggers it authenticates to AWS with short-lived **OIDC** credentials, so no access keys are stored anywhere.
![CI/CD](diagrams/arday-ci-cd.svg)

`git push` → **pytest** → GitHub **OIDC** → temporary AWS credentials → Docker image to **ECR** (`:<git-sha>`) → new **task definition revision** → **rolling deploy** with circuit-breaker rollback.
Terraform owns the infrastructure; the pipeline owns the task-definition revisions (`ignore_changes`).
**What this phase proves**
This phase moves into the delivery automation and security discipline expected of a mid-level Platform Engineer. Every push to `main` runs automated tests, builds a container image tagged with the git SHA, stores it in ECR under a retention lifecycle policy, and deploys it to ECS Fargate with automatic rollback. Authenticating via keyless GitHub OIDC scoped strictly to one repository and branch enforces tight IAM guardrails with zero static credentials.

Adding linting and a deployment circuit breaker pushes the pipeline beyond basic automation toward safer, self-recovering releases. **Gap to close next:** introduce formal branching and peer-review controls branch protection on `main`, pull-request checks running `terraform plan`, and a required review before any merge triggers a deploy.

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
- Redirect HTTP `:80 → 443` and use a newer TLS policy on the ALB
- More alarms (ALB `5XX`, unhealthy hosts, RDS storage) and ECS Container Insights
- Immutable ECR tags + scan on push; scope the deploy role's ECS permissions to specific ARNs
- Connect the ECS tasks to RDS (security group rule, task role, secrets)
- Production DB settings: backups 7+ days, deletion protection, Multi-AZ
- Deep-dive to some of the phases (e.g., golden AMIs, step scaling, and path-based ALB routing)
#### Beyond the infrastructure

Building the platform is only half the engineering work. Documenting every phase clearly enough for someone else to follow independently demonstrates practical technical writing, while structuring the walkthrough around real troubleshooting moments turns the repo into a usable guide for junior engineers. Including a monthly cost breakdown and teardown notes also reflects the commercial side of cloud engineering—being able to estimate, communicate, and control infrastructure spend.
### Credits & acknowledgements
- **W.J. Pearce**: this project started from his *Ultimate Beginner Cloud Project* challenge. Thank you for putting it out there; I took it as the base and kept extending it. ([W.J. Substack page](https://substack.com/@wjpearce))
- **Competency-driven approach**: Rather than treating each phase as a one-off tutorial, I structured the project around progressive cloud engineering measures clear capability benchmarks for each layer, testing my implementation against them, and refactoring wherever a gap showed up. That loop of *build → assess → refine* became a milestone in its own right.
- **My classmate(s) at UEL**: many of the hardest problems (NAT vs endpoints, OIDC trust, ECS networking) were solved in discussion with them. Thank you for the debates and the debugging sessions.

The original challenge belongs to its author. The extensions, the Terraform, the capability mapping and the diagrams in this repo are my own work.

### Conclusion
This project took me from clicking through the console to describing a complete, secure, observable and automatically deployed platform as code. The key lessons were network isolation by design, least privilege through roles (not keys), encrypting everything with one managed key, and letting a pipeline (not a person) ship changes.
