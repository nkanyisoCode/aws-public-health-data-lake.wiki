# Gantt 14 Day Plan

![Gantt-14-Day-Plan](https://www.plantuml.com/plantuml/svg/TPJDSjem58NtVegpwhIJU8fiVhqAXPc4cNI6b4NMmXB1nKYkBCDuruVe4_P9UYsex12u6sjaV-V-wCWFfUN6LliSRrnP6x9-A7WT5ZbNGM4oPSkKvn97ANTv7IoD_YbJ2mULY7hHC6Izi3S80fjP-kwn4S5iIw_nz_SVHE4haNZCx5Ernh8gjrWsqa59CfbMM5Xfk5in1ynvNOA5Wu0Mj8KVij1bPhMfiT6L4gTlNII2tNTAk0SJZeg0gKctcQKKbP4GEYtX8n7HFVY6qgBXpqmCp7HfyGccKckjT--fHCGUYZpK1xvfRKjhU84oDLbXEuaQgk-fs5C3OA7U92LxvlkruBY8H0myrNVKbM55xR2Qzftma7h89LStT4busCwBzNn18-19vWNbkzA3uqQ-eA6dnZHbkvMAO_NoZ2kHYB77HXwR0AiOT8mSETz9xBMeo3TTREAniSTOxpoqflaFpCaCFSzDReqjxdYCaTTFsWnJnVFQPdJYLxH9kcCqrXgDHLZ9j3APhM_LrF5QQpOMOouFaEg0EoXfZzhiBhZMRgpr6-jZjlWwcnDL62sQXyupkb8jrngEnU-7C7NRxZQUp3DzNL4PHQxhO6OajzBjy3IbQsO_dYO_bgtsoPUqDdoZpHwyAF8QduKyVBaSWIp-OquX4i7PDhygIPVw3elfTrWwsQxj4khl87s-HgFfvK4gGR-gu1y=)

## Source (PlantUML)

<details>
<summary>View PlantUML source</summary>

```
@startuml gantt-14-day-plan
printscale weekly
Project starts 2026-10-05

title Gantt Chart — 2-Week GitHub Push Plan

section Iteration 1 — Days 1-5
Day 1  Repository foundation      :d1, 2026-10-05, 1d
Day 2  Architecture docs          :d2, after d1, 1d
Day 3  Cost & runbook docs         :d3, after d2, 1d
Day 4  Bootstrap scripts            :d4, after d3, 1d
Day 5  Ingest Lambda                :d5, after d4, 1d

section Iteration 2 — Days 6-10
Day 6  Clean Lambda                 :d6, 2026-10-10, 1d
Day 7  Helper scripts               :d7, after d6, 1d
Day 8  Athena SQL                    :d8, after d7, 1d
Day 9  S3 data lake module           :d9, after d8, 1d
Day 10 Ingestion module              :d10, after d9, 1d

section Iteration 3 — Days 11-14
Day 11 Analytics module             :d11, 2026-10-15, 1d
Day 12 Security module              :d12, after d11, 1d
Day 13 Dev env + network            :d13, after d12, 1d
Day 14 CI/CD + prod + polish        :d14, after d13, 1d

section After Week 2 — AWS Deploy
Create AWS account                 :aws, after d14, 1d
terraform apply (dev)              :dep, after aws, 2d
Athena query + IAM tests           :prove, after dep, 1d

@enduml
```

Paste at [PlantUML online editor](https://www.plantuml.com/plantuml/uml/) to edit.

</details>

[← Back to Home](Home)
