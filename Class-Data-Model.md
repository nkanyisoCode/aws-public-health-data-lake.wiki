# Class Data Model

![Class-Data-Model](https://www.plantuml.com/plantuml/svg/fLN1Rjim3BthAuISsWt9EkmM546B5iMAjK3NRBS21YCpjbPBIYKwXZiCs4Vi2_SbesmdSRnqAB1B8l6HUe-aA9y50a-bAQGg88Hn2WHZur8iH7ZKTWKUJ0kT4tczA0clbRDp_OpoHEGwHObcHRKqQ1ReWn2agK3vzVP6NiGmUQaXYuVy_lbBNfGU25CvPr8vLpaQa4UNpe2syZQI7WkXkYXpZvbsLduNKhxrpJfvn7eg0-kmcJmzlViqc_L02mOtQ3Jhu1B5X_PjdIlLApQZBGqRn-E8A5TQylNHSTn0bh4dIsstfNsqhhAy-R7HTmMAFY8Kb5_RL2iWv_-XzAfJMYFugTIM6dsRm3sLFU-Tmr-fxK9PPEPytKVNK9JidgBI1egs58dH8J0-bGld2WJRcJskTS1qQCP074i3e72GOfe0yU4CiWlkAi8T6vJYnGJl_ZF17LfQJLjaA-KUlw5YyVUksclAaEKLxJXSJzyGSF4WEDjpRQxIKyb3OqbRbC-EVvmjwfusgEOMLY5tr6eBhlHga7p6zKzYYTj2H-DI5pZKltJUn6QeiDwGUwXQrZXkbTSK-LMlJHUncNSyyvgsq_LowdiLsj3ne_1KOcDQ0UN3_5Las8bORRWmZIhYqCbsjB_m53O2kjdZrNRmUDrD7QySvUXZyEvL6BqVCPiSdKmcRqO7ft4gSmXo9lRkvMl237UrzDZ5TdpZyQodMeX-6oUJsR2iqwuADs0MAJnmTc13h5yG0yyOV5X7YbwlyM30JjS_tVfpC9LyZJNV9WOVx19q4NCKmZg-8Wj7v8nqoqDIk05p_kDdcr_f-GUfsaVy7Ti_b-XhMF1xlzOWpxbD5dY9LPWokgwIDIYbRKEQXD8OQBhCG9MxX79MaBiYJJAk9D-CL4OrGfpnaZz9uWy=)

## Source (PlantUML)

<details>
<summary>View PlantUML source</summary>

```
@startuml class-data-model
skinparam classAttributeIconSize 0
hide empty members

title UML Class Diagram — Curated Star Schema (Domain Model)

class DimRegion {
  +region_key: string <<PK>>
  +region_name: string
  +iso_code: string
  +region_type: enum
  --
  +country()
  +aggregate()
  +unknown()
}

class FactHealthIndicator {
  +region_key: string <<FK>>
  +year: int
  +indicator_code: string <<FK>>
  +indicator_name: string
  +indicator_category: string
  +value: decimal
  +is_missing: boolean
  +is_revised: boolean
  +is_estimated: boolean
  +loaded_at: datetime
}

class DimIndicator {
  +indicator_code: string <<PK>>
  +indicator_name: string
  +indicator_category: string
  +indicator_unit: string
}

class RejectedRow {
  +region_name: string
  +year: int
  +indicator_code: string
  +value: decimal
  +reject_reason: string
  --
  quarantine zone only
}

class RawSnapshot {
  +source: string
  +ingest_date: date
  +filename: string
  +format: csv
  --
  raw zone — write once
}

class CleanPartition {
  +indicator_code: string
  +year: int
  +format: parquet
  +path: string
  --
  clean zone — partitioned
}

enum RegionType {
  country
  aggregate
  unknown
  other
}

DimRegion "1" -- "0..*" FactHealthIndicator : has >
DimIndicator "1" -- "0..*" FactHealthIndicator : measures >
DimRegion --> RegionType

RawSnapshot ..> CleanPartition : clean Lambda\ntransforms
CleanPartition ..> FactHealthIndicator : derives
CleanPartition ..> DimRegion : derives
CleanPartition ..> RejectedRow : validation\nfailures

note bottom of FactHealthIndicator
  Stored in S3 curated/
  Queryable via Athena views:
  vw_vaccination_summary
  vw_who_threshold_gaps
end note

@enduml
```

Paste at [PlantUML online editor](https://www.plantuml.com/plantuml/uml/) to edit.

</details>

[← Back to Home](Home)
