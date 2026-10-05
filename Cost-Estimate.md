# Cost Estimate (dev, af-south-1)

[← Back to Home](Home)

## Core pipeline (~$0.60/month)

S3, Lambda, EventBridge, Glue Crawler, Athena, CloudWatch — minimal usage, destroy when not working.

## Optional add-ons (disable when not needed)

| Service | Est. cost if left on |
|---------|---------------------|
| RDS db.t4g.micro | ~$12–18/month |
| Secrets Manager VPCE | ~$14/month |
| GuardDuty + Config | ~$3–8/month |

## Cost controls

1. AWS Budget alert at 80% of $5/month
2. Lifecycle rules on raw/ and athena-results/
3. Feature flags off in dev (RDS, GuardDuty, Config, VPC endpoints)
4. Parquet instead of CSV in clean zone

[← Back to Home](Home)
