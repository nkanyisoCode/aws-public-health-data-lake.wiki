# Deployment AWS Infrastructure

![Deployment-AWS-Infrastructure](https://www.plantuml.com/plantuml/svg/TLRRRkCs47tNLmoCejX5uSrc3Up3FXGhKrh7g7n99A-1mY-qHCjgAD9BKWdS84K_eb_OB-cGeXn7JcqueNWEXpF3CqDzrOOgqzGS2dRWybWpOORqKGVwlX87gcWDGXOiDKVEGB7SK55oTeRcN3P57mvCPN1YDKiWEfc5gAAbNVBlt_z0k4vXAdQAQgEQt3GA5pbJCB0GiSEDeBkXbetP3wy7y1G4u7o1mRBPyYh7zOOfmSm0g8Pvd245y8FnL3kQ6nWirjC8IFfz8swoR9awdfr3slEBjPIf1wOuqzfv9YHyNnB7NQx6tcOkwuCKDeZ1L9HC6qXelIteHYoFPYy5Z3vSVt9hfab_GVo0_yQgAags4O-CtVCZv4eAHu_7hvq9Q_edcaj73ar7yqKKUnyAQkYMQYH5E487xXcCc_oUcOruae-2gUVXdb6EwUA83P-OU7XsPfBmjyu8m4xoWYaOAFfuvT2xSDs3SiweQ46InE6y3pUA6bPumkgk1_zeK1Z2L8ArZDjLsATGisU23XNJ3JVQkn6dZlNS2pQHfJx5IVFSdjClhUoCeXLl8rnCqjU9n3E4wuyVtFVg-lD6l9C7Kqb1-Nktmk9jIhocLFM0KK7QR55I4Fu-fEqHhCRNfzoTdIgnEJgfe6US96UX_9_zRMV_qyd-IzHtKGfBgKsfM7gRN6o0yDaEPswb8vZWDe_qk16nA0wo4iPBALvUa5ckcD4meuAMJ6s4goYi7GRn4dfRfZDdu5ohY1rDbMk7X_CmkQoM2MyO4DGQPyhH9kHDYfCqmJzSbYqlkY26JZMmbkg-LB8vjDjcD_roHdrMvWW_m-BGkfR6v8qw3cTm9x7isx8DPy752QF4rjJaUmWvLNLB9EkBBCvJY6jK8jAOCdxBUVgclUmaMP9Tn8UDRznWcsXFRBoABbA5fLL43GPd3-UzJzHRTeWKkweyev5lazTv8jCh4hNGb4Hld5nbRfejXBaLWTw8nJHgk-Ba9knpCwOKtKbLGsfGVHk1CjowadKhiczf5cQnsnyzmDuibUzYiIYnKNXjH767EMbfuuKL1AwJ3uU_Odk5Br1Wj-EI5a4yVfaqgYfHn04-s3diQZYvRCnY-mVUIu5zjlF4Sj4zPhjoG18_QRjSzu0TpGzTw_BZ2R4BxMtfvTm1jh8GEdG5FeAsIvtmcSDjHMEv5RXjHVa9jTDVe2irS67XLcv7B07ykR6LEVvUlCL5EiSEjAJgHyFC2SGsYX1EgIFWrNbe49ft9cm4jqdGvOZO5E7HINLovzLKcp4hPPAveMkp_bBgdf7lkpAMhWuyWYAnEMdq7dLIiC0-s_bE2fvcYn3N5tKb_0j840Y9MTnAOsGDScSRDGh7txhujdB4EtoLfLEqq4960dsGLG7pCEkQ7swAx7T__JJwU5NBzm4J1LYxGV0LX_Yw4_m7)

## Source (PlantUML)

<details>
<summary>View PlantUML source</summary>

```
@startuml deployment-aws
skinparam nodeStyle rectangle
skinparam cloudStyle rectangle

title UML Deployment Diagram — AWS Infrastructure

cloud "AWS Cloud\naf-south-1" {

  node "Public Internet" as NET {
    artifact "OWID CSV\nHTTPS" as OWID
  }

  node "Serverless — no VPC" as PUB {
    component "Ingest Lambda\nPython 3.12" as IL
    component "EventBridge\nweekly cron" as EB
  }

  node "Amazon S3" as S3NODE {
    database "Data Lake Bucket\n{owner}-health-lake-{env}" as LAKE {
      folder "raw/" as RAW
      folder "clean/" as CLEAN
      folder "curated/" as CUR
      folder "quarantine/" as QUAR
      folder "athena-results/" as RES
    }
    database "Logs Bucket\naccess + cloudtrail" as LOGS
  }

  node "VPC 10.0.0.0/16\n(optional)" as VPC {
    node "Private Subnet AZ-a" as SUB1 {
      component "Clean Lambda\n(optional)" as CL
    }
    node "Private Subnet AZ-b" as SUB2 {
      database "RDS PostgreSQL\n(optional)" as RDS
    }
    component "S3 Gateway\nEndpoint" as S3EP
    component "Secrets Manager\nInterface EP (optional)" as SMEP
  }

  node "Analytics" as ANAL {
    component "Glue Crawler" as GC
    component "Glue Data Catalog" as GDC
    component "Athena Workgroup" as ATH
  }

  node "Security & Ops" as SEC {
    component "IAM Roles" as IAM
    component "CloudWatch Alarms" as CW
    component "SNS Email Alerts" as SNS
    component "CloudTrail" as CT
    component "AWS Budget" as BUD
    component "GuardDuty (opt)" as GD
    component "AWS Config (opt)" as CFG
  }

  node "CI/CD" as CICD {
    component "GitHub Actions\nOIDC" as GHA
    component "Terraform State\nS3 bucket" as TFSTATE
  }
}

actor "Data Engineer" as DE
actor "Analyst" as AN

OWID --> IL : download
EB --> IL : trigger
IL --> RAW : PutObject
RAW --> CL : S3 event
CL --> CLEAN
CL --> CUR
CL --> QUAR
CL --> GC : StartCrawler
CL --> S3EP : private S3 access
CL --> SMEP : RDS credentials
CL --> RDS : optional load
GC --> GDC
GDC --> ATH
ATH --> CLEAN : scan Parquet
ATH --> RES : query output
AN --> ATH : SQL

IL --> CW : errors
CL --> CW : errors
CW --> SNS
CT --> LOGS
S3NODE --> LOGS : access logs
DE --> GHA : push code
GHA --> TFSTATE
DE --> IAM : admin deploy

note bottom of VPC
  Ingest stays OUTSIDE VPC
  to avoid NAT Gateway cost (~$30/mo)
end note

@enduml
```

Paste at [PlantUML online editor](https://www.plantuml.com/plantuml/uml/) to edit.

</details>

[← Back to Home](Home)
