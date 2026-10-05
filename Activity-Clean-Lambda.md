# Activity Clean Lambda

![Activity-Clean-Lambda](https://www.plantuml.com/plantuml/svg/RLJRRXen47tVhnYbBr1184AgAb3K94lIHYKA2ctoWeISzR2uUEsDFKjAeqZzY7vXlwHZBn0QvM5ldZENSsPcJpm9HrMXGMIaLehMxKoZC6qjYdif4hzKfXHE53lxcSYMkRELaQdLri6xY_EBy_JyBQHr4jq6TVgns-rzI19If16-NutWT0E3eH9vyFlx-m-a8JcCOd8OEvkXzyhaIHBhJ9B-f0UuGaFWC4ErGZar3ISUE-yFCx-2w_iVc57gK13AvY19r1mQNt4DqTt3ew851FZK22C1ZToS1UzFJQ056cYiqJSJWFvdf3eWp9qjW5EpA_oo1WV1V8D2GZgv1MN8Gia1XOUX8771R6h85MhY11BX-kvo27Fh2a70Q6rDllcCmDEor6iE95KcYFKga8JaKCpkAhqzQi7msxZNWh7LVF-2vLcl6Vqc5D8wgJoo8hco1WmdzpM_oyarP5QY3rXk3eiV40UtGYkE7jwrjUK1FB4T88WLJR16uLgRWAsfMGbT8NJRHztkJgHL03QZNwXVoa0hpWw4mZr6OW2ekRI6Cc_Y7GPvKMvTfgRkK3oUSHkzDPimBCsStvxvOjsMyR1_vnGXZ8Lxg91U63BzM4ddQQVeSoTmEkuCDluWSg7CVfIiSc5gEb8LivhvOLa77hm5c_EOpnOeD2rckopx7g-o175ljdITVVI0FvMdrqEtb-cXudKof0nsjZhntF8seASP2uOrcwt4nZR_KugVMwNwgT0QScxYOLo4MSQ3hD4rcZnVrhGb5ZmkzKIDR1wsXPU5-vDgMyaxGTaYs3pPCjbFrfyiLHdtrY5LpW3_1CeIvJ6v2byyOa792J_vHvFy0m==)

## Source (PlantUML)

<details>
<summary>View PlantUML source</summary>

```
@startuml activity-clean-lambda
skinparam activityBackgroundColor #FEFECE
skinparam activityBorderColor #A80036

title UML Activity Diagram — Clean Lambda Processing

start

:S3 event received\n(raw/*.csv ObjectCreated);

if (Key starts with raw/\nand ends with .csv?) then (yes)
  :GetObject from S3 raw zone;
  :Read CSV into pandas DataFrame;
  :Melt wide OWID format to long format;
  :Apply indicator metadata\n(MCV1, DTP3, Pol3, HepB3);
  :Standardise region names\nand ISO codes;
  partition "Validation loop" {
    if (Valid year, region,\nvalue 0-100?) then (valid)
      :Add to clean dataset;
    else (invalid)
      :Add to rejected dataset\nwith reject_reason;
    endif
  }
  fork
    :Write Parquet partitions\nclean/{indicator}/year=/;
  fork again
    :Write curated/dim_region.parquet;
    :Write curated/fact_health_indicator.parquet;
  fork again
    if (Rejected rows exist?) then (yes)
      :Write quarantine/rejected/\ningest_date=/;
    else (no)
    endif
  end fork
  :Call glue.start_crawler()\n(on-demand);
  :Log stats to CloudWatch;
  stop
else (no)
  :Skip — return skipped=true;
  stop
endif

@enduml
```

Paste at [PlantUML online editor](https://www.plantuml.com/plantuml/uml/) to edit.

</details>

[← Back to Home](Home)
