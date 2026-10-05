# Component Terraform Modules

![Component-Terraform-Modules](https://www.plantuml.com/plantuml/svg/VLNDZjis4BxpAOWz5l0QGMx1OX5PTXmZibTTEGc2j5YCALecbY9Lah8X50Nw47t2Fac7ecHvPQCdKJCVP-QRFtwq3eohIqcPBYkjk78Jnus1lJObiQz2LM2W7BIPQoIdXZC7gf2S42SS2hwk4nht63eNKFXR__xz3ztsrkXQvxNabf0As2iKdDwTFKsvEjffpeztz4z2wSyIXBft-zyfMBgELXilGosAZc1iA_uMFMTUl4DZNEKzUXR5NnQREVdhmaqP74zpSF0YuPK7BsTEz6VsdivgjEDQ6zdxjzf4x3bh6D9yzdPQJBBwj7YB2WPeggLWJOj9dvAH8LtOIqV9qpAx6QbG1RTEQ7KLwQhLq0JANGwjaTN8IImvg4j0F08iZlYP6P4NWL0BMiokChBHJkm50nz7bvVDA9XeJPzrdnByUtUJ3IYGZHFCNh5PofhJEPPb1pR4iPpFRa1Y0oV9JK34Rm6HEt05zBishuNHTTM2ektdcw5OpceZN7FT0PkCRdKbM62woKPElcTOECnOADpiwtoST5tdMmD2XfHlHoHgCFcyTat7yTfuhDLU5E7of-NDs1Lt9oHvHnyUTEMB0lBnSSpZMng7yKZZgu8kmV4JD7IHTkLSf2CCPuOx73ciMC7D6RX6uAs8Jc3uGTUM_tzCp_CCnyAwml3irwGrYQAR5fbW-NMN2FUvtj6drJnmyuUtY5HYo_jE37ENHAD6ZQfADWCWIjFaX_VlTmkTJ1xzo9_FE53dStnnzgqvNC0EEVzWika7Ybsua_obAzEWzVJFMfFRGUE93Af2k4EzUz4YPuIiaYukr9-mOt7dmcbA5hCkH1HRTk0-QmJdiWiMfNY3-m4dyOK5mo5l3VocWZ7cbyIqnonz59b_2Rf18oZfANV7mKvt5qTiKFnHSzEWsjRIuOP7k_VtVLxwncX_MTldFI2avWomRVyHFuiFaqbW2HBm9Uf5yI2AjwtxTeVYo0m_f7i3MW--xv4PKkxthcTHQXHOBoP4-RCHnS5HlUzst1VUO5KEe1WlCPSVK0IrqoNkGXRuKuTNS4PGerMRsb_kcJtIkf8QSe8l4lM62Vc8HtnVoNy=)

## Source (PlantUML)

<details>
<summary>View PlantUML source</summary>

```
@startuml component-terraform
skinparam componentStyle rectangle

title UML Component Diagram — Terraform Modules

package "terraform/envs/dev" {
  [main.tf] as MAIN
  [dev.tfvars] as VARS
  [backend.tf] as BACKEND
}

package "modules/data_lake" {
  component [S3 Bucket] as S3
  component [Lifecycle Rules] as LIFE
  component [Bucket Policy] as POL
  component [Logs Bucket] as LOGS
}

package "modules/ingestion" {
  component [Ingest Lambda] as IL
  component [Clean Lambda] as CL
  component [EventBridge Rule] as EB
  component [S3 Notification] as S3N
  component [IAM Roles] as IAM1
}

package "modules/analytics" {
  component [Glue Database] as GDB
  component [Glue Crawler] as GC
  component [Athena Workgroup] as ATH
}

package "modules/security" {
  component [SNS Topic] as SNS
  component [AWS Budget] as BUD
  component [CloudTrail] as CT
  component [GuardDuty] as GD
  component [AWS Config] as CFG
}

package "modules/network" <<optional>> {
  component [VPC] as VPC
  component [S3 Gateway EP] as S3EP
  component [Secrets Manager EP] as SMEP
}

package "modules/warehouse" <<optional>> {
  component [RDS PostgreSQL] as RDS
}

package "modules/cicd" {
  component [GitHub OIDC] as OIDC
  component [Plan Role] as PLAN
  component [Apply Role] as APPLY
}

MAIN --> S3
MAIN --> IL
MAIN --> CL
MAIN --> GDB
MAIN --> SNS
MAIN --> VPC : enable_network
MAIN --> RDS : enable_rds
MAIN --> OIDC : enable_github_oidc

IL --> S3 : write raw/
EB --> IL : schedule
S3N --> CL : S3 event
CL --> S3 : read raw/\nwrite clean/
CL --> GC : StartCrawler
GC --> GDB
GC --> S3 : read clean/
ATH --> S3 : query results

CL ..> VPC : optional VPC config
CL ..> RDS : optional secret
SNS <-- IL : alarm
SNS <-- CL : alarm
CT --> LOGS
CFG --> LOGS

BACKEND ..> [S3 State Bucket] : remote state

note right of S3N
  Key enhancement:
  automatic clean trigger
  on raw/*.csv upload
end note

@enduml
```

Paste at [PlantUML online editor](https://www.plantuml.com/plantuml/uml/) to edit.

</details>

[← Back to Home](Home)
