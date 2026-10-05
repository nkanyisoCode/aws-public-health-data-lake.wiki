# Architecture

[← Back to Home](Home)

This project extends the [public-health-etl-pipeline](https://github.com/nkanyisoCode/public-health-etl-pipeline) data engineering work by moving storage, scheduling, security, and monitoring into AWS.

## Data flow

```
OWID CSV (public HTTPS)
        |
        v
EventBridge (weekly schedule)
        |
        v
Ingest Lambda (no VPC)  -----> CloudWatch alarm -> SNS email on failure
        |
        v
S3 raw/owid/ingest_date=YYYY-MM-DD/*.csv
        |
        |  S3 ObjectCreated event (automatic)
        v
Clean Lambda (optional VPC) -----> quarantine/ for bad rows
        |
        +--> S3 clean/{indicator}/year=YYYY/*.parquet
        +--> S3 curated/dim_region/, fact_health_indicator/
        |
        v
Glue Crawler (on-demand, triggered by clean Lambda)
        |
        v
Glue Data Catalog -> Athena SQL
```

## S3 layout

```
s3://{owner}-health-lake-{env}-{account_id}/
  raw/owid/ingest_date=2026-10-05/vaccination_coverage.csv
  clean/measles_mcv1/year=2025/part-0000.parquet
  curated/dim_region/part-0000.parquet
  curated/fact_health_indicator/part-0000.parquet
  quarantine/rejected/ingest_date=2026-10-05/part-0000.parquet
  athena-results/          # auto-expire after 7 days
```

## Bucket strategy

| Approach | This project | Tradeoff |
|----------|--------------|----------|
| One bucket, zone prefixes | Tutorials | Simple, cheap |
| **One bucket per environment** | **Chosen** | Isolation, separate IAM/state |
| One bucket per zone | Enterprise | Maximum isolation |

## Networking (optional)

- Ingest Lambda stays **outside VPC** (no NAT Gateway cost).
- Clean Lambda can run in private subnets when RDS is enabled.
- S3 Gateway Endpoint keeps S3 traffic on AWS network.
- Secrets Manager interface endpoint is optional (~$7/month per AZ).

## Terraform modules

`data_lake`, `network`, `ingestion`, `analytics`, `warehouse`, `security`, `cicd` — see [Component Terraform Modules](Component-Terraform-Modules).

[← Back to Home](Home)
