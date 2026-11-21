## Serverless AI Tutor Chatbot; Terraform Infrastructure (AWS)

End-to-end Terraform configuration provisioning a serverless, event-driven AI Tutor Chatbot on AWS (`eu-west-2` London) for **Hodan School** (anonymised reference workload). Designed against the AWS Well-Architected Framework to deliver 24/7 academic support across Maths, Science, English, and Computer Science for 1,000+ concurrent students with sub-2-second response targets.

### Architecture

![AI Tutor Chatbot Architecture](AI-Chatbot-Tutor.png)

#### Request Flow
```text
Student / Teacher / Admin
        │
        ▼
Amazon CloudFront (HTTPS CDN) ──► Amazon S3 (Private Static Web App, SSE)
        │
        ▼
Amazon API Gateway (REST POST /chat) ◄── Amazon Cognito (RBAC: Students, Teachers, Admins)
        │
        ▼
AWS Lambda (Python 3.12, 512 MB, Provisioned Concurrency = 5)
   ├──► Amazon Lex (English GB NLU — 5 Subject Intents)
   ├──► Amazon DynamoDB (On-Demand Session History + TTL)
   └──► Amazon CloudWatch (Logs, Metrics, Alarms & Dashboard)
```

### Web Application Preview

![Hodan School AI Tutor Web Application](ai-tutor-web-app.png)

*Student-facing web interface hosted on a private S3 bucket and delivered over HTTPS via CloudFront, displaying real-time Amazon Lex intent classification.*

---

### Key Engineering Highlights & Implementation Specs

* **Zero Cold-Start Latency:** AWS Lambda (`hodan-ai-tutor-handler`, Python 3.12) runs with `512 MB` memory and `5` provisioned concurrency instances, achieving `~936 ms` execution times (using ~90 MB peak memory) well within the `<2s` p95 SLA.
* **Natural Language Understanding (Amazon Lex):** `HodanTutorBot` configured with the `English (GB)` locale and 5 intents: `MathsHelp`, `ScienceHelp`, `EnglishHelp`, `ComputerScienceHelp`, and `FallbackIntent`.
* **Role-Based Access Control (RBAC):** Amazon Cognito (`HodanUserPool`) enforces token validation via an API Gateway authorizer across three groups (`Students`, `Teachers`, and `Admins`), backed by least-privilege IAM execution roles.
* **Session Persistence & Privacy:** Amazon DynamoDB (`HodanSessions`) runs in on-demand capacity mode with `userId` (partition key) and `sessionId` (sort key), AES-256 encryption at rest, and automated TTL expiry. Static assets are served exclusively through CloudFront Origin Access Control with S3 public access blocked.

#### AWS Well-Architected Alignment

| Pillar | Implementation |
| :--- | :--- |
| **Security** | TLS 1.2+ in transit, AES-256 at rest, Cognito RBAC, least-privilege IAM, private S3 origin |
| **Reliability** | Multi-AZ managed serverless services targeting 99.9% availability with automatic failover |
| **Performance Efficiency** | Provisioned concurrency on Lambda eliminates cold starts to maintain `<2s` responses |
| **Cost Optimisation** | Pay-as-you-go serverless model with zero upfront CapEx (`$129.56/month` modelled) |
| **Operational Excellence** | Infrastructure as Code via Terraform; centralised CloudWatch logs, alarms, and dashboards |
| **Sustainability** | Event-driven compute avoids idle server utilisation; deployed in `eu-west-2` (London) |

---

### Estimated Monthly Cost Breakdown (`eu-west-2`)

Modelled via the AWS Pricing Calculator for **1,000 monthly active students** (~50,000 queries/month):

| Service | Configuration | Monthly Cost (USD) |
| :--- | :--- | :--- |
| **Amazon Lex** | 50,000 text request/response interactions + training | $87.50 |
| **AWS Lambda** | 512 MB, 5 provisioned concurrency instances (730 hrs) | $38.31 |
| **Amazon DynamoDB** | On-demand capacity, 5 GB storage | $1.93 |
| **Amazon CloudFront** | 10 GB data transfer out | $0.93 |
| **Amazon S3** | 10 GB static web hosting storage | $0.72 |
| **Amazon API Gateway** | 50,000 REST API calls | $0.17 |
| **Amazon Cognito** | Free tier (< 50,000 MAUs) | $0.00 |
| **Infrastructure Total** | **$1,554.72 / year ($0 upfront)** | **$129.56** |

*Optional:* Adding an **AWS Developer Support** plan (`$29.00/month`) brings the total operational estimate to **$158.56/month**.

---

### Terraform File Structure

| File | Purpose |
| :--- | :--- |
| `provider.tf` | AWS provider (`eu-west-2`) and Terraform version constraints |
| `variables.tf` | Configurable input variables (bucket names, environment tags) |
| `iam.tf` | Least-privilege IAM execution roles and service policies |
| `s3.tf` | Private S3 bucket with versioning and server-side encryption |
| `cloudfront.tf` | CloudFront CDN distribution with Origin Access Control |
| `cognito.tf` | User pool and `Students`, `Teachers`, `Admins` RBAC groups |
| `dynamodb.tf` | `HodanSessions` table (on-demand capacity, encryption, TTL) |
| `lambda.tf` | Python 3.12 handler with provisioned concurrency |
| `lex.tf` | Amazon Lex bot (`HodanTutorBot`) with subject intents |
| `apigateway.tf` | REST API (`POST /chat`) with Cognito authorizer |
| `cloudwatch.tf` | Log groups, metric alarms, and operational dashboard |
| `outputs.tf` | API endpoint URL, CloudFront domain, and Cognito pool IDs |

---

### Deployment

#### Prerequisites
* AWS CLI configured with target account credentials
* Terraform `>= 1.3.0`

#### Provisioning & Teardown
```bash
terraform init
terraform plan
terraform apply
```
Full deployment completes in approximately 3–5 minutes. To tear down all resources:

```bash
terraform destroy
```

#### Operational Notes & Future Improvements
* **Globally Unique Bucket Name:** Update `s3_bucket_name` in `variables.tf` if the default name is already claimed.
* **Amazon Lex Build Step:** After `terraform apply`, trigger a bot locale build in the Amazon Lex console before sending live queries.
* **Non-Production Cost Control:** Provisioned concurrency accounts for `~$38.31/month` of the Lambda estimate; set concurrency to `0` in dev/test environments to eliminate idle charges.
* **Planned Enhancement:** Automate the retraining feedback loop by routing low-confidence Amazon Lex intent logs from CloudWatch into a review queue rather than relying solely on manual teacher flagging.
