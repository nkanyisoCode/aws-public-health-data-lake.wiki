# Runbook

[← Back to Home](Home)

## When ingestion fails

1. Check logs: `aws logs tail /aws/lambda/health-lake-ingest-dev --since 1h`
2. Common causes: OWID URL change, timeout, IAM denied on `raw/*`
3. Manual retry: invoke ingest Lambda with `{"ingest_date": "YYYY-MM-DD"}`
4. Confirm SNS email subscription is confirmed

## When cleaning fails

1. Check logs: `aws logs tail /aws/lambda/health-lake-clean-dev --since 1h`
2. Inspect quarantine: `aws s3 ls s3://BUCKET/quarantine/rejected/ --recursive`
3. Confirm raw CSV exists under `raw/owid/ingest_date=.../`

## When Athena returns no data

1. Confirm Parquet: `aws s3 ls s3://BUCKET/clean/ --recursive`
2. Start crawler: `aws glue start-crawler --name health-lake-clean-dev`
3. Query in workgroup `health-lake-dev`, database `health_lake_dev`

## Emergency destroy

```bash
cd terraform/envs/dev
terraform destroy -var-file=dev.tfvars
```

[← Back to Home](Home)
