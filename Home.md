# Public Health Data Lake — Architecture Wiki

All project diagrams live here on the **GitHub Wiki**, not in the main code repository.

## UML diagrams

| Diagram | Description |
|---------|-------------|
| [Use Case Diagram](Use-Case-Diagram) | Actors and system capabilities |
| [Sequence — Ingestion Pipeline](Sequence-Ingestion-Pipeline) | End-to-end ingest → clean → query flow |
| [Class — Data Model](Class-Data-Model) | Star schema domain entities |
| [Component — Terraform Modules](Component-Terraform-Modules) | Module dependencies |
| [Deployment — AWS Infrastructure](Deployment-AWS-Infrastructure) | AWS services and nodes |
| [Activity — Clean Lambda](Activity-Clean-Lambda) | Clean Lambda processing steps |
| [State — S3 Object Lifecycle](State-S3-Object-Lifecycle) | Data movement through S3 zones |
| [Gantt — 14-Day Plan](Gantt-14-Day-Plan) | Iteration 1 / 2 / 3 timeline |

## Mermaid workflow diagrams

| Page | Description |
|------|-------------|
| [Architecture Overview](Architecture-Overview) | Runtime pipeline, 14-day plan, repo structure, IAM zones |

## Project links

- [Code repository](https://github.com/nkanyisoCode/aws-public-health-data-lake)
- [GitHub Issues (14-day plan)](https://github.com/nkanyisoCode/aws-public-health-data-lake/issues)
