# Data Engineering for Learner Analytics & Machine Learning

Source material: An anonymised workplace data-engineering implementation. Internal identifiers, infrastructure details, personally identifying information, and exact operational figures are intentionally excluded from this public summary.

## Business Case

A large training programme generated millions of learning-status records across learners, programmes, and changing completion states. An existing training-standards report helped teams identify current training gaps. A future analytics initiative aimed to help teams intervene earlier when learners showed signs of stalling.

Both needs depended on the same prerequisite: **dependable, current, traceable learning-history data**.

The source was not a simple table with one row per learner. A learner could have several programmes, and each programme could accumulate multiple status records over time. Reloading the complete history after every update would become increasingly inefficient. Keeping only the latest extract would remove the lineage needed to understand change. Unnecessary personal fields also needed to stay out of the analytical platform.

This project built the Bronze and Silver engineering foundation required before introducing Gold analytical outputs or predictive modelling. It was a data-platform implementation, not a model-deployment or dashboard project.

## What Was Delivered

- Historical migration of millions of learning-status records into Azure Databricks and Delta Lake
- An initial typed Silver table, followed by a repeatable design that seeded Bronze and rebuilt Silver from Bronze successfully
- Incremental learning-system API ingestion into an append-only Bronze layer
- Bronze-to-Silver transformation producing clean, typed, current records
- Unity Catalog organisation for the Bronze, Silver, and Ops datasets
- Separate ingestion watermarks, Silver processing bookmarks, run logs, staging tables, and validation results in the Ops layer
- Dry-run controls, post-write reconciliation, and recovery through Delta table history
- Removal of unnecessary personal free-text fields before persistent analytical storage

## Azure Databricks Architecture

The implemented architecture uses ordinary Azure Databricks engineering components rather than a managed delta-pipeline product:

| Component | Role in the delivered platform |
| --- | --- |
| Databricks Python/PySpark notebooks | Retrieve and validate API pages, remove unnecessary fields, classify changes, and write Bronze versions |
| Databricks PySpark/SQL notebooks | Map Bronze records into the Silver schema, perform conditional merges, run checks, and maintain processing state |
| Spark compute and JDBC | Execute transformations and parallel reads for the one-time migration from the existing historical SQL copy |
| Delta Lake | Provide the Bronze, Silver, and Ops tables, transaction guarantees, schema enforcement, and recovery history |
| Unity Catalog | Organise the platform's schemas and tables and provide the access-control boundary |
| Databricks secret-backed connections | Supply credentials to notebooks without embedding their values in this public summary |

[View the abstract Databricks architecture diagram](./assets/images/projects/learner-analytics-data-engineering.svg)

## Initial Historical Migration

Before implementing incremental loading, I profiled the historical source through aggregate analysis: record grain, unique identifiers, repeated histories, statuses, date ranges, missing values, and programme coverage. This established that the source already contained an append-style history and that a learner could legitimately have many programme records.

An initial copy established a typed Silver Delta table with consistent column naming, explicit mappings, and suitable clustering. The design was then strengthened by introducing Bronze as the persistent historical foundation:

- Representative API samples were compared with the existing historical SQL copy.
- Parallel JDBC reads seeded the accepted history into Bronze without requesting the complete history again from the API.
- Bronze records were mapped back into Silver.
- Reconciliation compared source, Bronze, and Silver results, including a successful Silver rebuild from Bronze.

This meant the final architecture did not depend on repeated access to the historical SQL copy. Bronze became the preserved source of history for repeatable Silver processing.

## Bronze Layer — Preserved Source History

**Bronze is an append-only Delta Lake history of accepted source versions.** Its purpose is lineage, inspection, and replayability—not direct business reporting.

Each accepted version includes processing context such as origin, load identity, arrival time, and a content fingerprint. Unnecessary personal fields are removed before storage.

| Incoming situation | Bronze behaviour | Why it matters |
| --- | --- | --- |
| A new source record arrives | Append its first Bronze version | New history enters the platform |
| An existing record changes at the source | Append the changed version | Earlier and later versions remain available |
| A retry or lookback returns an identical record | Skip it using identity and content comparison | Overlapping extracts do not create duplicate stored copies |
| A run fails before commit | The committed Bronze table remains unchanged | A partial extract does not become trusted history |

Bronze therefore provides a stable record of what was received and allows Silver to be rebuilt without asking the source for its entire history again.

## Silver Layer — Clean, Current Records

**Silver is the clean, typed, current-record view of Bronze history.** It contains one current row per source record ID—not one overall row per learner, because each learner can legitimately have several programme records.

Silver processing starts after the previous successful Silver bookmark. It selects newly committed Bronze versions, resolves the latest available version for each source ID, maps the result into the Silver schema, and applies a conditional Delta merge.

The transformation:

- Standardises field names and data types against an explicit schema
- Retains lineage identifying the processing run responsible for each written row
- Uses null-aware comparison to distinguish real changes from equivalent values
- Inserts missing records, updates genuine changes, and leaves identical records untouched
- Prevents duplicate candidate versions for the same source ID from entering the merge

The merge is content-driven: a matching ID alone does not cause an update. This makes repeated runs idempotent and avoids rewriting large numbers of unchanged rows.

Pre-write checks cover record identity, uniqueness, type conversion, mappings, and transformation consistency. Post-write checks cover duplicates, row counts, ID coverage, and whether every intended record was applied. A failed post-write check triggers Delta-based recovery; the Silver bookmark advances only after successful validation.

## Ops Layer — Pipeline State and Controls

The **Ops layer contains the control tables that make Bronze and Silver processing inspectable and safely repeatable**. Its watermarks and bookmarks represent two different kinds of progress:

| Control | What it remembers | What it prevents |
| --- | --- | --- |
| Ingestion watermark | How far API retrieval has progressed through source IDs and update dates | Requesting the full source history repeatedly |
| Silver bookmark | Which committed Bronze arrivals have already been transformed | Reprocessing old Bronze batches or skipping successful work |

Run-log tables record execution status and aggregate processing outcomes. Staging tables hold the current run's intermediate records for inspection. Dry-run defaults allow retrieval, transformation, and checks to execute without changing trusted Bronze or Silver tables. Together, these controls turn the notebooks into a repeatable operating workflow rather than a collection of one-off scripts.

## What the Final Delivered State Looks Like

The final implementation is a collection of **queryable Delta tables and controlled Databricks notebooks**, not an end-user application:

| Delivered output | What a reviewer would find | How it is used |
| --- | --- | --- |
| Bronze Delta table | Accepted source versions with processing lineage and change detection | Inspecting history, retrying safely, and rebuilding Silver |
| Silver Delta table | One clean, typed, current row per source record ID, maintained through validated conditional merges | Downstream profiling and preparation for purpose-built analytics |
| Ops Delta tables | Run status, reconciliation results, watermarks, bookmarks, and staging data | Troubleshooting, controlled repetition, and auditing processing progress |

The historical migration and a real incremental API-to-Bronze-to-Silver cycle were executed and reconciled successfully. Bronze preserves the evidence; Silver provides the convenient current view; Ops makes the movement between them controlled and recoverable.

A new Power BI interface was **not** part of this delivery. Existing reporting remained separate, and no stall-risk scores were presented as live. Domain-specific joins, report-ready aggregates, and model features were not implied merely because Silver existed.

## Future Gold Scope — Not Delivered Here

A **Gold layer** would serve a specific analytical requirement, such as learner-by-programme-by-week model features or report-ready presentation tables. Later design concepts included snapshot features, model-training datasets, versioned prediction outputs, and scheduled scoring.

Those concepts are excluded from the delivered result. No Gold model dataset, trained model, MLflow promotion, automated weekly scoring, or live prediction dashboard is claimed. Bronze, Silver, and Ops are the trustworthy foundation on which that future work would depend.

## Privacy and Security by Design

Unnecessary personal free-text fields were excluded at ingestion rather than merely hidden in a downstream report. Verification relied on aggregate checks instead of publishing person-level examples. This public note deliberately omits real identifiers, production resource paths, exact operational counts, notebook source, and individual records.

## Portfolio Takeaway

The project demonstrates the difference between copying a table and engineering a maintainable data platform: understanding historical grain before modelling, moving from a one-time Silver copy to a replayable Bronze foundation, introducing incremental API ingestion, maintaining a current Silver view through idempotent merges, and using Ops state, reconciliation, and Delta recovery to make the system dependable. It addresses a real training-standards business requirement while keeping delivered engineering clearly separate from future Gold and ML ambitions.
