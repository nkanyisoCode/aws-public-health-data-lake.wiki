# Use Case Diagram

![Use-Case-Diagram](https://www.plantuml.com/plantuml/svg/TLNRRjj837sVho3yr09nczYv2aLGtv04QB6jlTcy25Wm4YtFUZIZpYMETh50Fw9Vs2yfHvOIEsqVRD137buFwVVEe_MXL10SzJFahnMXygk-mZK9HKiFte2LnSf3BYrbNXejt5hg2YsMK66sne8MlbO4KOswKBHZW9atTgl63JbJaX1UUlvvwmWc716c4eje-lthD_WKxfNCuBf90gRe4Jvm9c0qZEuMGZJkeDSePhgGciYc-bLjmkiUe8Ffh3EPFP3sOolpWbAzo5QK1qMsCPgDEwCvLSPwgOkOJNGqqgXgvxVEvhUTtPNqr-4UHatvBjMJcxUJQMDpTJqIugbmwFskW0LxfR87_mc8lOwjXjxjv2Y1BZVO4ArLdUe_xcwcm3cHYz6QA6ouZniaC3KRhGpcK3KXKxsT74mMVxMOmJvcoB6u6fuJRi1fhDpA-5HB3OjXy_QlqTH2X_lGumGcYb03wXmUKCaSFRSrZ-LXyAP4BpDKgcxXn_lmamJkhFG4dz1-2HGvbUgiSRWJysGVT9h0E4YLGnOiHyjJ7SaAZjjLOWivtOUS9V0vCEqqZvHYPKsgOCt6jO2pVS1v0dCg98-cSzpquqg5o4sFoXGjy7mVU14ZaQqXjY3L6ycD7_aLQOJ5vmyjvkB5h0zvQ5GfK_DqbnQTjo7pmLAB_vEinQMnPJVomnVuevXjHlA1TucvpBFZjQXaHOhBXILAnSuwy0l2735ZFXej8vqputmRSnnuFpoxm-Um0_6_4BCnzFkN3V7u0s_UH7a02Rnx9tbq8QVBIn5VjbP3beUjVCnMp2YA2oZYpotuv2TmfpdzhUQiqT2Z9vqtYfCsnhc8i6Vvl9KlX9ZEkimFT-IZ7NaWU6kVZUQtlm37KalK0HLuFdy5sMTTB50PvZjpnihA2w4Datjx9SsofTcS_k6pG5lwWSC75hrXnPSdYhw5oj9IFlBZg-5XFySQwB6Ijdujk628NblVzyRpbcsTDxoumGcK9juDbpGa_3jUx0FMF5sE0zvMlcQycIw-CnS2Bs5z09hynjZr0MGootSYlMUH_ml43m==)

## Source (PlantUML)

<details>
<summary>View PlantUML source</summary>

```
@startuml use-case-health-lake
left to right direction
skinparam packageStyle rectangle
skinparam actorStyle awesome

title Use Case Diagram — Public Health Data Lake on AWS

actor "Data Engineer\n(you)" as DE
actor "EventBridge\nScheduler" as EB
actor "Reporting User\n(Analyst)" as RU
actor "GitHub Actions\nCI/CD" as GHA

rectangle "Public Health Data Lake System" {
  usecase "UC1: Schedule weekly\nOWID ingestion" as UC1
  usecase "UC2: Download public\nhealth CSV" as UC2
  usecase "UC3: Store raw snapshot\nin S3 raw zone" as UC3
  usecase "UC4: Clean and validate\ndata automatically" as UC4
  usecase "UC5: Write Parquet to\nclean zone" as UC5
  usecase "UC6: Build curated\nstar schema" as UC6
  usecase "UC7: Quarantine\ninvalid rows" as UC7
  usecase "UC8: Register schema\nin Glue Catalog" as UC8
  usecase "UC9: Query data\nwith Athena SQL" as UC9
  usecase "UC10: Deploy infrastructure\nwith Terraform" as UC10
  usecase "UC11: Receive alert\non pipeline failure" as UC11
  usecase "UC12: Monitor cost\nwith Budget alarm" as UC12
}

EB --> UC1
UC1 ..> UC2 : <<include>>
UC2 --> UC3
UC3 --> UC4 : S3 event
UC4 ..> UC5 : <<include>>
UC4 ..> UC6 : <<include>>
UC4 ..> UC7 : <<extend>>
UC5 --> UC8
UC6 --> UC8
UC8 --> UC9

DE --> UC10
DE --> UC11
DE --> UC12
GHA --> UC10
RU --> UC9

DE --> UC2 : manual trigger
DE --> UC4 : local script

note right of UC7
  Rejected rows saved to
  quarantine/ prefix
  (30-day expiry)
end note

note bottom of UC10
  IaC modules: data_lake,
  ingestion, analytics,
  security, network, cicd
end note

@enduml
```

Paste at [PlantUML online editor](https://www.plantuml.com/plantuml/uml/) to edit.

</details>

[← Back to Home](Home)
