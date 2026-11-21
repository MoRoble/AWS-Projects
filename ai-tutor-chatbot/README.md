## Serverless AI Tutor Chatbot; Terraform Infrastructure (AWS)

End-to-end Terraform configuration provisioning a serverless, event-driven AI Tutor Chatbot on AWS (`eu-west-2` London) for **Hodan School** (anonymised reference workload). Designed against the AWS Well-Architected Framework to deliver 24/7 academic support across Maths, Science, English, and Computer Science for 1,000+ concurrent students with sub-2-second response targets.

### Architecture Flow

```text
Student / Teacher / Admin
        │
        ▼
Amazon CloudFront (HTTPS CDN) ──► Amazon S3 (Private Static Web App, SSE)
        │
        ▼
Amazon API Gateway (REST /chat) ◄── Amazon Cognito (RBAC: Students, Teachers, Admins)
        │
        ▼
AWS Lambda (Python 3.12, 512MB, Provisioned Concurrency = 5)
   ├──► Amazon Lex (English GB NLU, Subject Intents)
   ├──► Amazon DynamoDB (On-Demand Session History + TTL)
   └──► Amazon CloudWatch (Logs, Metrics, Alarms & Dashboard)
