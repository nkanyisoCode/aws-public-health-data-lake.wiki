# Architecture Overview (Mermaid)

[← Back to Home](Home)

---

## 1. Runtime data pipeline (AWS)

```mermaid
flowchart TB
    subgraph Public["Public internet"]
        OWID["OWID vaccination CSV"]
    end

    subgraph Schedule["Automation"]
        EB["EventBridge weekly schedule"]
    end

    subgraph Ingest["Ingest layer — no VPC"]
        IL["Ingest Lambda"]
    end

    subgraph Storage["S3 Data Lake"]
        RAW["raw/ dated CSV"]
        CLEAN["clean/ Parquet"]
        CURATED["curated/ star schema"]
        QUAR["quarantine/ rejected"]
        ATH["athena-results/"]
    end

    subgraph Process["Processing"]
        CL["Clean Lambda S3 event"]
        GC["Glue Crawler on-demand"]
    end

    subgraph Query["Analytics"]
        GDC["Glue Data Catalog"]
        ATHENA["Athena SQL"]
    end

    subgraph Ops["Monitoring"]
        CW["CloudWatch alarms"]
        SNS["SNS email"]
    end

    OWID --> IL
    EB --> IL
    IL --> RAW
    RAW -->|ObjectCreated| CL
    CL --> CLEAN
    CL --> CURATED
    CL --> QUAR
    CL --> GC
    GC --> GDC
    GDC --> ATHENA
    IL -.-> CW
    CL -.-> CW
    CW --> SNS
```

---

## 2. Fourteen-day plan (three iterations)

```mermaid
flowchart LR
    subgraph I1["Iteration 1 — Days 1-5"]
        D1["Day 1 README"]
        D2["Day 2 Docs"]
        D3["Day 3 Runbook"]
        D4["Day 4 Scripts"]
        D5["Day 5 Ingest"]
    end

    subgraph I2["Iteration 2 — Days 6-10"]
        D6["Day 6 Clean"]
        D7["Day 7 Helpers"]
        D8["Day 8 SQL"]
        D9["Day 9 S3 TF"]
        D10["Day 10 Ingest TF"]
    end

    subgraph I3["Iteration 3 — Days 11-14"]
        D11["Day 11 Analytics"]
        D12["Day 12 Security"]
        D13["Day 13 Dev env"]
        D14["Day 14 CI/CD"]
    end

    D1 --> D2 --> D3 --> D4 --> D5
    D5 --> D6 --> D7 --> D8 --> D9 --> D10
    D10 --> D11 --> D12 --> D13 --> D14
```

---

## 3. IAM roles and S3 zones

```mermaid
flowchart LR
    subgraph Roles["IAM roles"]
        R1["ingest — write raw/"]
        R2["clean — read raw write clean curated quarantine"]
        R3["reporting — read clean curated Athena"]
    end

    subgraph Zones["S3 prefixes"]
        Z1["raw/"]
        Z2["clean/"]
        Z3["curated/"]
        Z4["quarantine/"]
    end

    R1 -->|PutObject| Z1
    R2 -->|GetObject| Z1
    R2 -->|PutObject| Z2
    R2 -->|PutObject| Z3
    R2 -->|PutObject| Z4
    R3 -->|GetObject| Z2
    R3 -->|GetObject| Z3
```

[← Back to Home](Home)
