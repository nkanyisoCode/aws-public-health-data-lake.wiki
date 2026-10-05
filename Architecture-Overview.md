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

## 2. IAM roles and S3 zones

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
