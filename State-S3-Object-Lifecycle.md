# State S3 Object Lifecycle

![State-S3-Object-Lifecycle](https://www.plantuml.com/plantuml/svg/VLJRRjD047tVhnYLDy3gJG9QLLKJEocH2hdrWi2esjZJUAaps-wk6m92ueaFG7nXluHPEubDAJmaMisSFMTspeoFh9F65RCS-E0miBk1ddp2n0bxhUX66ZchCl1L0BHbSZqrkg0qrBas1mT6pWyFuKctszbgxpm6I7AKv27XgywBSEzHI66OF_MWTZlgTDkFWMuBBeMS8gpqmYZQ4T-4SChb26TlJc1SLXafEVKrtt__1P5q4lhbQ-14NM6ou6hWD6FUQGRZNNYl2QqG7vv-X20uX4ZFATSonHJseN_HYy0WbszHYAe56vtF3Wt97CQwC0bkWBJGUNUwIdCtDk4BavQ9KUi2LXtopLk2UhDPuUI4Amd7vp5PaZSsqwwwiirlMk86HYTehQ9fcHgC-k4gLJQreHIUT5fleMvsGsqWpMs13jX9RfNI5DDa0OfIbKYd3Jo31KfJiJJ4bvuqDSv6qFIgeP6gsQN1APENo6YxJbt9n5rcA7ENNQv5IrIteLQRsn0SdhMyuX_6DqGDUb_PAgFdDgQvSXdR9QqcMrrlyBTSXYHXMA1PbCdMwUlQqXjbC5rQEH2YCGL-ABoz_2lFesqUZ1vDqV90oTaabJ4D2bUDcE2i1tcZ6CRZLSL3hehhZ0dla9meqnuNUhBGExRckfEvgXvKmwA7i3hL_NTg-3UvQjABi2gM6y70uxpWQUH9pT74vAsqFESMR9BXJ8feZHNT-hXwBpUDATRxjH_JxbOAzpz--esaL9eqwBLYsbi6ZtEPA3HY-B_RM9eYV7KrI9Ok1WPjaJkx6TFBDL2GPY-DccOEz9LV8u1pVW6F9EyFy3NUjvI35qOnK5E2py4ROa3ptzn71L8AdkSXM-ZP-akOG-Bh-G8c2uwM2ySTpJqdZrzW2chm7F6HFwtYDm==)

## Source (PlantUML)

<details>
<summary>View PlantUML source</summary>

```
@startuml state-s3-object
skinparam state {
  BackgroundColor<<raw>> #FFE0B2
  BackgroundColor<<clean>> #C8E6C9
  BackgroundColor<<curated>> #BBDEFB
  BackgroundColor<<quarantine>> #FFCDD2
}

title UML State Diagram — Data Object Lifecycle Through S3 Zones

[*] --> Downloaded : OWID release

state "External Source" as EXT
state "raw/ zone" as RAW <<raw>> {
  state "Immutable CSV\nsnapshot" as R1
}
state "Processing" as PROC
state "clean/ zone" as CLEAN <<clean>> {
  state "Parquet partition\nby indicator + year" as C1
}
state "curated/ zone" as CUR <<curated>> {
  state "dim_region" as D1
  state "fact_health_indicator" as F1
}
state "quarantine/ zone" as QUAR <<quarantine>> {
  state "rejected rows\nwith reasons" as Q1
}
state "Athena Query" as ATH
state "Expired" as EXP

Downloaded --> EXT
EXT --> R1 : Ingest Lambda\nPutObject
R1 --> PROC : S3 ObjectCreated\nevent
PROC --> C1 : Clean Lambda\nvalid rows
PROC --> D1 : Clean Lambda
PROC --> F1 : Clean Lambda
PROC --> Q1 : Clean Lambda\ninvalid rows

C1 --> ATH : Glue Crawler\nregisters schema
D1 --> ATH
F1 --> ATH

R1 --> EXP : Lifecycle:\n30d → Standard-IA\n90d → Glacier
Q1 --> EXP : Lifecycle:\n30d expire
ATH --> EXP : athena-results/\n7d expire

note right of R1
  Versioning enabled
  Write once, never overwrite
end note

note right of C1
  Overwritten only by
  clean role on re-run
end note

@enduml
```

Paste at [PlantUML online editor](https://www.plantuml.com/plantuml/uml/) to edit.

</details>

[← Back to Home](Home)
