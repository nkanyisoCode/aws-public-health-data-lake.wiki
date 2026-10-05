# Security Decisions

[← Back to Home](Home)

## Encryption

| Layer | Decision |
|-------|----------|
| At rest | SSE-S3 (AES256) on all buckets |
| In transit | Bucket policy denies non-HTTPS requests |
| RDS | `storage_encrypted = true`; credentials in Secrets Manager |

## IAM least privilege

| Role | Can do | Cannot do |
|------|--------|-----------|
| ingest | Write `raw/*` | Write clean/curated |
| clean | Read raw/, write clean/curated/quarantine/ | Write raw/ |
| reporting | Read clean/curated/, Athena | Any write |

## Audit

- CloudTrail + S3 access logging
- Optional GuardDuty and AWS Config (disable to save cost)

## CI/CD

GitHub Actions uses **OIDC** — no long-lived AWS keys in GitHub secrets.

[← Back to Home](Home)
