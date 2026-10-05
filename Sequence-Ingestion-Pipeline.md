# Sequence Ingestion Pipeline

![Sequence-Ingestion-Pipeline](https://www.plantuml.com/plantuml/svg/bLNTZXet5BxtKnnjfGgKJESYTvMemWwKh0GitTbaLOLgPUmJS36UYUq1eIXI7Y9Fs2VfEVD3PfCgQhW0P7_dVD_vzSiGfO_LmKB0znKwXObnMmpH52ufJOdME1HXRrmflJo0nr0MBk02Gv1Rl4PRdCRU5oU8lke3EtSjS6pDre525z4B4Ksq2AyNSyXR64oCtBBTFvy-mqsd07w6pA9q90bMdHWXLImyN4sFvEtQ6xt5jHieJ_0JujwUXrSW0qol1Ic9HfbIkWXNZLEOoyD6Ip9m1RnPPGtsPYwqZ78Z0yBLxSFDXExBQcEDWbVtzwkyGV75Kv_v2vYG7JdTamOlJsaDp5_SVOEhrQxTieZcdL6IesknqwVOEk0lCekIeT9-4PlDloT2iNaAgl8oeaxNxdr5zN2HCjU9ovxQpso5a95uYvu9NQBn89rks6R_XMQ-jSlesnRR1ZRv2ZUEEtG4UYZyVkkBggnXu_jNNVd65DGvnEPu-NKEYae_oAXsQ_SCycLUenQtIo568yZL3dLbKSEbLM4q4jDhI7wZKiAlr437OeymQEuVgROuP5vpf7zSRK8HbWjAwDdq7evIAUFgia2Mln7rLTBvenFOd2E6rf0AJAUhAjvk_aOLcz8N9wFJ7kFeJ_eaYqKocQH2Ov-UewWR8j7Uq2-ehiif3dPUSqo9eo78F78rOV2B2iUXu2j2PFrGgGkGFVRYf4R9Ud9dsCg50Sdbc8ODL-UAe-GnQAtgivNq0PzJUgpXc9wl7IqCfwNNXcR5uvOI5eIqiO40RO8W03hUh9ycTaRJ7hic_M2Svb4e_CVqZDAFqlzXsVQrDeV7Xlq7ZDvHQXvtI6ftZnVkLA2bK8pxaG1wG-MHhyYxGAVRrCtOBEVDsixLODZlW6n-wUE3h9COefTT7rzWD7haw2BZ3gM6ThoVNGQyXT3ySGNhFabVbrmhe8LcgMLxnEIHYSSwsHKAA1H_PiRnabtGRBBgwNoQFPc7jTkSsqeBnbpOxZ0KzjZoGAYZwH2Dv5pHAckJ1eEZaNG-R21Ck2J87xK8UbOg6qEjxdTfREKHIXbth8v7xkrF7lLVP4CxW8oQxGX83u-lK_wzUpxgs6YL0Aaq5YHL9Ghnaef6hv_u5m==)

## Source (PlantUML)

<details>
<summary>View PlantUML source</summary>

```
@startuml sequence-ingestion-pipeline
skinparam responseMessageBelowArrow true
skinparam sequenceMessageAlign center

title UML Sequence Diagram — Ingestion & Cleaning Pipeline

actor "EventBridge\n(cron weekly)" as EB
participant "Ingest Lambda\n(no VPC)" as IL
database "OWID\n(public HTTPS)" as OWID
participant "S3 Data Lake\nraw/" as S3R
participant "S3 Event\nNotification" as S3E
participant "Clean Lambda\n(optional VPC)" as CL
participant "S3 Data Lake\nclean/ curated/\nquarantine/" as S3C
participant "Glue Crawler\n(on-demand)" as GC
participant "Glue Data\nCatalog" as GDC
participant "Athena\nWorkgroup" as ATH
actor "Analyst" as AN
participant "CloudWatch\n+ SNS" as MON

== Scheduled ingestion ==
EB -> IL : Invoke (ingest_date)
activate IL
IL -> OWID : GET vaccination CSV
OWID --> IL : CSV bytes
IL -> S3R : PutObject\nraw/owid/ingest_date=YYYY-MM-DD/
deactivate IL

== Event-driven cleaning ==
S3R -> S3E : ObjectCreated (.csv)
S3E -> CL : Invoke (S3 event)
activate CL
CL -> S3R : GetObject (raw CSV)
S3R --> CL : CSV data
CL -> CL : Parse, validate,\nstandardise regions
alt valid rows
  CL -> S3C : PutObject Parquet\nclean/{indicator}/year=/
  CL -> S3C : PutObject Parquet\ncurated/dim_region/
  CL -> S3C : PutObject Parquet\ncurated/fact_health_indicator/
else invalid rows
  CL -> S3C : PutObject Parquet\nquarantine/rejected/
end
CL -> GC : StartCrawler()
deactivate CL

== Schema registration ==
activate GC
GC -> S3C : Read clean/ + curated/
GC -> GDC : Create/Update tables
deactivate GC

== Ad-hoc query ==
AN -> ATH : SELECT vaccination\nby region
ATH -> GDC : Resolve table schema
ATH -> S3C : Scan Parquet (via S3)
ATH --> AN : Query results

== Failure path ==
IL -[#red]-> MON : Lambda error
CL -[#red]-> MON : Lambda error
MON -> AN : SNS email alert

@enduml
```

Paste at [PlantUML online editor](https://www.plantuml.com/plantuml/uml/) to edit.

</details>

[← Back to Home](Home)
