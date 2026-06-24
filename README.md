# Lakehouse Table Formats Demo

A hands-on notebook comparing **Delta Lake** and **Apache Iceberg** — the two dominant open table formats for lakehouse architectures — using PySpark on a synthetic sales dataset.

## What's covered

### Delta Lake (Demos 1–3)
| Demo | Topic |
|------|-------|
| 1 | Create a Delta table, write sales data, inspect the file layout (Parquet + `_delta_log`) |
| 2 | **MERGE** (upsert): update existing rows and insert new ones in a single atomic operation |
| 3 | **Time travel**: query any past version by number; compare two versions to see exactly what changed |

### Apache Iceberg (Demo 4)
| Demo | Topic |
|------|-------|
| 4 | Create a partitioned Iceberg table, explore snapshots, use `VERSION AS OF` time travel, inspect the metadata layout (JSON + Avro manifests) |

---

## Prerequisites

| Requirement | Version |
|-------------|---------|
| Python | 3.8+ |
| Java (OpenJDK) | 11 |
| Apache Spark | 3.5.0 |
| delta-spark | 3.2.0 |
| pyiceberg | latest (`pyarrow`, `pandas` extras) |
| Iceberg Spark runtime JAR | `iceberg-spark-runtime-3.5_2.12-1.4.2.jar` |

The first cells handle installation automatically via `pip` and `conda`. The Iceberg JAR is downloaded directly from Maven Central at runtime if not already present.

---

## Setup

```bash
# Clone / open the notebook in JupyterLab or VS Code
# Then run cells top-to-bottom — each section is self-contained
```

The notebook sets `PYSPARK_SUBMIT_ARGS` before importing PySpark so both extensions load correctly in the same Spark session.

---

## Key concepts demonstrated

### Delta Lake
- **Transaction log** (`_delta_log/`): every write appends a JSON entry, giving you ACID semantics and a full audit trail
- **MERGE**: one SQL operation that updates matching rows and inserts new ones atomically
- **Time travel**: `spark.read.format("delta").option("versionAsOf", 0).load(path)` to query any historical state

### Apache Iceberg
- **Snapshots**: each write produces an immutable snapshot; the metadata chain (JSON + Avro manifests) tracks which files belong to each snapshot
- **Partition evolution**: data is physically stored by `order_date` without embedding it in the path at query time
- **Time travel**: `SELECT * FROM table VERSION AS OF <snapshot_id>`

### Delta vs Iceberg — file layout at a glance
```
Delta Lake                       Apache Iceberg
─────────────────────────────    ─────────────────────────────────────
sales/
  part-*.snappy.parquet          sales/data/order_date=2024-01-15/
  _delta_log/                      *.parquet
    00000...json   ← log         sales/metadata/
    00001...json                   v1.metadata.json  ← snapshot chain
                                   snap-*.avro       ← manifest lists
                                   *-m0.avro         ← manifests
```

---

## Dataset

A small synthetic sales table used throughout:

| id | customer | product    | amount  | order_date |
|----|----------|------------|---------|------------|
| 1  | Alice    | Laptop     | 1200.00 | 2024-01-15 |
| 2  | Bob      | Phone      | 800.00  | 2024-01-16 |
| 3  | Charlie  | Tablet     | 450.00  | 2024-01-17 |
| 4  | Diana    | Headphones | 150.00  | 2024-01-18 |
| 5  | Eve      | Monitor    | 350.00  | 2024-01-19 |
