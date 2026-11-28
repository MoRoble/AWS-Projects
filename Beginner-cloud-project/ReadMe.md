## Arday Beginner Cloud Project ☁️

A production-style web platform on AWS, built phase by phase: first by hand in the console, then fully in **Terraform**, and finally shipped by a **GitHub Actions → ECS Fargate** pipeline.

> Built as a self-directed, competency-driven engineering project, progressing from foundational console builds to automated, production-style Infrastructure as Code. Region: **eu-north-1 (Stockholm)** · Domain: **arday.cloud**

![Architecture overview](arday-overview-arch.drawio.svg)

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
docs/diagrams/    Architecture diagrams (.drawio sources in src/)
```

---

### Phase 1 · Networking
![Network](Network-model-arday.png)

- VPC `10.0.0.0/16` across **3 Availability Zones**, with three subnet tiers: public, private app, private DB
- One NAT gateway for outbound traffic from private subnets; an S3 gateway endpoint keeps S3 traffic inside AWS
- **Why:** nothing except the load balancer is reachable from the internet

### Phase 2 · Security: security groups, IAM & encryption
![Security groups](arday-Security-Group.drawio.svg)
![IAM & encryption](docs/diagrams/03-iam-encryption.png)

- Security groups chained `alb-sg → ec2-app-sg / ecs-tasks-sg → rds-sg`: each tier only accepts traffic from the tier in front of it
- Separate IAM roles per workload (EC2, ECS task execution, GitHub deploy); no access keys
- One **KMS customer-managed key** (rotation on) encrypts RDS, EBS, S3 and the DB secret

### Phase 3 · Compute & load balancing / Phase 5 · CDN & DNS
![Request flow](Request-flow-arday.svg)

1. Route 53 resolves `arday.cloud`, `app.arday.cloud`, `cdn.arday.cloud`
2. **ALB :443** (ACM cert) routes by host header: default → EC2 Auto Scaling, `app.*` → ECS Fargate
3. `cdn.*` → WAF → CloudFront → private S3 (Origin Access Control)

- **Why one ALB?** Host-header routing serves both apps, which saves about $18/month on a second ALB
- **Why two certificates?** The ALB needs a regional cert; CloudFront only accepts **us-east-1**

### Phase 4 · Data
![Data tier](arday-data-tier-arday.drawio.svg)

- RDS PostgreSQL 16 in private DB subnets, encrypted with the CMK and not publicly accessible
- The master password is **created and rotated by RDS in Secrets Manager**; connection details are in SSM
- The DB subnet group spans 3 AZs, so the database is Multi-AZ ready

### Phase 6 · Observability & cost
![Observability](docs/diagrams/06-observability.png)

- App logs → CloudWatch Logs (CloudWatch agent on EC2, `awslogs` on ECS)
- Dashboard covering CPU, ALB requests / 5XX and RDS connections / storage
- CPU alarm → SNS email; target tracking scales the ASG at 50% CPU
- AWS Budget: $20/month, with alerts at 80% and 100%

### Phase 7 · CI/CD
![CI/CD](docs/diagrams/07-cicd.svg)

`git push` → **pytest** → GitHub **OIDC** → temporary AWS credentials → Docker image to **ECR** (`:<git-sha>`) → new **task definition revision** → **rolling deploy** with circuit-breaker rollback.
Terraform owns the infrastructure; the pipeline owns the task-definition revisions (`ignore_changes`).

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
