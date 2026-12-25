# Intelligent AWS Cost Optimization Platform

> **Status:** Abstract & Design Stage (Course Project — Cloud Infrastructure and Services, `25CS2206E`, A.Y. 2026–2027)

A cloud-based platform designed to help users monitor, understand, and reduce Amazon Web Services (AWS) expenditure. The system analyzes historical usage and billing data, flags unusual spend spikes with configurable alerts, and surfaces actionable cost-optimization recommendations for human review—**never automatically modifying or deleting cloud resources**.

📄 **Project Abstract:** [docs/abstract.pdf](docs/abstract.pdf)

---

## Planned Architecture & Flow

```text
AWS Cost Explorer / CUR (Data Exports)
            │
            ▼
        Amazon S3  ──►  AWS Glue + Amazon Athena  (catalog & query)
            │
            ▼
        AWS Lambda ──►  Amazon DynamoDB  (settings & recommendations)
            │
            ├──► Amazon SNS          (threshold & anomaly alerts)
            ├──► Amazon API Gateway  (dashboard API)
            └──► Amazon CloudWatch   (monitoring & logs)
```

## Planned AWS Services

| Service | Purpose |
|---|---|
| **AWS Cost Explorer** | Billing and usage trends |
| **AWS Cost and Usage Reports (CUR) / Data Exports** | Granular cost & usage data ingestion |
| **Amazon S3** | Raw and processed billing data storage |
| **AWS Lambda** | Serverless processing, anomaly checks, and recommendation logic |
| **AWS Glue** | Data cataloging and organization |
| **Amazon Athena** | Serverless SQL querying over cost datasets |
| **Amazon DynamoDB** | User settings and recommendation records |
| **Amazon SNS** | Email / configured spend-threshold notifications |
| **Amazon API Gateway** | Backend API layer for the centralized dashboard |
| **Amazon CloudWatch** | Operational monitoring and logging |
| **AWS IAM** | Fine-grained access control across resources |

## Key Goals

- Centralized dashboard for service-wise, daily, and monthly AWS spending
- Anomaly detection using historical usage patterns and configured thresholds
- Review-first optimization recommendations (underutilized resources, rightsizing) without automatic destructive changes

## Team

Course: **Cloud Infrastructure and Services (25CS2206E)** — Team 3, Section 13 (Bowrampet, Hyderabad)

- R. Vishnu Vardhan (`2520090166`)
- K. Amruthavalli (`2520090070`)
- Sharath (`2520090062`)

## License

This project is licensed under the [MIT License](LICENSE).
