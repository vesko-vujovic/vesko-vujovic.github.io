---
title: "Why CLUSTER BY Didn't Speed Up Your Delta Table (and the 2 Commands That Fix It)"
date: 2026-12-06T09:00:00+01:00
draft: false
description: "You added CLUSTER BY to your Delta table, but a one-device query still reads every file. Here is why, and the steps that fix it."
tags:
  - databricks
  - delta-lake
  - liquid-clustering
  - data-engineering
  - performance-optimization
  - big-data
cover:
  image: "/posts/delta-cluster-by/delta-cluster-by-cover.png"
  alt: "delta-cluster-by-liquid-clustering"
  caption: "delta-cluster-by-liquid-clustering"
---

![delta-cluster-by-cover](/posts/delta-cluster-by/delta-cluster-by-cover.png)

You have a `sensor_readings` table with 50 million rows. Analysts keep asking for one device over the last 7 days, and the query reads every file. So you add `CLUSTER BY`, and nothing gets faster.

The reason is simple. `CLUSTER BY` only sets a label. It does not move any data. Here is the whole story in four steps.

This is the example of the sample data we have created for this demo:

![Sample sensor_readings data](/posts/delta-cluster-by/sensor-readings.png)

## Demo data setup

```python
dbutils.widgets.text("catalog", "main")
dbutils.widgets.text("schema", "default")
dbutils.widgets.text("n_rows", "50000000")
dbutils.widgets.text("n_devices", "20000")
dbutils.widgets.text("n_files", "100")
dbutils.widgets.text("target_file_size", "8mb")

CATALOG = dbutils.widgets.get("catalog")
SCHEMA = dbutils.widgets.get("schema")
N_ROWS = int(dbutils.widgets.get("n_rows"))
N_DEVICES = int(dbutils.widgets.get("n_devices"))
N_FILES = int(dbutils.widgets.get("n_files"))
TARGET_FILE_SIZE = dbutils.widgets.get("target_file_size")

TABLE = f"{CATALOG}.{SCHEMA}.sensor_readings"
DAYS = 30
START_DATE = "2026-10-01"
LAST7 = "2026-10-24"          # data covers 2026-10-01 .. 2026-10-30, so this is the last 7 days
TEST_DEVICES = [4217, 17, 9981]  # the first one is used for the timed query

# Keep write behavior predictable. Some confs are not settable on serverless, that is fine.
for conf in [
    "spark.databricks.delta.optimizeWrite.enabled",
    "spark.databricks.delta.autoCompact.enabled",
]:
    try:
        spark.conf.set(conf, "false")
    except Exception as e:
        print(f"Could not set {conf}: {type(e).__name__}")

print("Table:", TABLE)


from pyspark.sql import functions as F
import time

spark.sql(f"DROP TABLE IF EXISTS {TABLE}")

regions = ["eu-west", "eu-central", "us-east", "us-west", "ap-south", "ap-east", "sa-east", "af-south"]
firmware = ["1.0", "1.1", "1.2", "2.0", "2.1", "2.2"]

df = (
    spark.range(N_ROWS)
    .withColumn("device_id", (F.rand(seed=1) * N_DEVICES).cast("long"))
    .withColumn(
        "event_time",
        (F.unix_timestamp(F.lit(START_DATE), "yyyy-MM-dd") + (F.rand(seed=2) * DAYS * 86400).cast("long")).cast("timestamp"),
    )
    .withColumn("event_date", F.to_date("event_time"))
    .withColumn("region", F.element_at(F.array(*[F.lit(r) for r in regions]), (F.rand(seed=3) * len(regions)).cast("int") + 1))
    .withColumn("firmware_version", F.element_at(F.array(*[F.lit(f) for f in firmware]), (F.rand(seed=4) * len(firmware)).cast("int") + 1))
    .withColumn("temperature", F.round(F.rand(seed=5) * 50, 2))
    .drop("id")
    .repartition(N_FILES)
)

df.write.format("delta").mode("overwrite").saveAsTable(TABLE)
spark.sql(f"ALTER TABLE {TABLE} SET TBLPROPERTIES ('delta.targetFileSize' = '{TARGET_FILE_SIZE}')")

print("Rows:", spark.table(TABLE).count())

```

### Then the measurments needed in the demo

```python
results = []
last_version = {"v": -1}

def detail():
    return spark.sql(f"DESCRIBE DETAIL {TABLE}").collect()[0]

def num_files():
    return detail()["numFiles"]

def current_version():
    return spark.sql(f"DESCRIBE HISTORY {TABLE} LIMIT 1").collect()[0]["version"]

def optimize_files_changed():
    """Files removed and added by OPTIMIZE commits since the previous measure() call."""
    rows = (
        spark.sql(f"DESCRIBE HISTORY {TABLE}")
        .filter(f"version > {last_version['v']} AND operation = 'OPTIMIZE'")
        .collect()
    )
    removed = sum(int((r["operationMetrics"] or {}).get("numRemovedFiles", 0)) for r in rows)
    added = sum(int((r["operationMetrics"] or {}).get("numAddedFiles", 0)) for r in rows)
    return removed, added

def ideal_files(device_id):
    return spark.sql(
        f"""
        SELECT COUNT(DISTINCT _metadata.file_path) AS c
        FROM {TABLE}
        WHERE device_id = {device_id} AND event_date >= '{LAST7}'
        """
    ).first()["c"]

def show_ranges(title, n=8):
    """Min and max device_id per file: the numbers data skipping works with."""
    print(title)
    display(
        spark.sql(
            f"""
            SELECT regexp_extract(_metadata.file_path, '[^/]+$', 0) AS file,
                   MIN(device_id) AS min_device,
                   MAX(device_id) AS max_device,
                   COUNT(*) AS row_count
            FROM {TABLE}
            GROUP BY 1
            ORDER BY 1
            LIMIT {n}
            """
        )
    )

def measure(step, label):
    d = detail()
    if step.startswith("0_") and d["numFiles"] != N_FILES:
        raise RuntimeError(
            f"Baseline expects the freshly written table with {N_FILES} files, found {d['numFiles']}. "
            "Run all cells from the top, in order."
        )
    ideal = [ideal_files(dev) for dev in TEST_DEVICES]
    removed, added = optimize_files_changed()
    marker = f"/* demo_clustering:{step} */"
    t0 = time.time()
    spark.sql(
        f"""
        {marker}
        SELECT COUNT(*) AS n, AVG(temperature) AS avg_temp
        FROM {TABLE}
        WHERE device_id = {TEST_DEVICES[0]} AND event_date >= '{LAST7}'
        """
    ).collect()
    secs = round(time.time() - t0, 2)
    row = {
        "step": step,
        "label": label,
        "clustering_columns": str(d["clusteringColumns"]),
        "total_files": d["numFiles"],
        "files_with_device_last7d_avg": round(sum(ideal) / len(ideal), 1),
        "files_with_device_last7d_per_device": str(ideal),
        "optimize_files_removed": removed,
        "optimize_files_added": added,
        "query_seconds_noisy": secs,
    }
    results.append(row)
    last_version["v"] = current_version()
    print(row)

measure("0_baseline", "No clustering, freshly written")
show_ranges("Baseline: min and max device_id per file")
```

## The problem: every file holds every device

For each file, Delta stores the smallest and largest device_id inside it. A query for one device skips every file whose range does not include that device.
In our table, the files looked like this:

![Baseline: 100 files, each covering almost all device ids](/posts/delta-cluster-by/100-files.png)

`Pay close attention to the detail that each file contains all device_ids. You see this by min and max device_id per file`

Every file covers every device, so no file can be skipped. This is normal for streaming data. Device 2 reports at 15:15, again at 15:16, again at 15:17, and so does every other device. Files are written in the order data arrives, so each file holds a little of every device.

![Event timeline and overlapping files](/posts/delta-cluster-by/event-timeline-overlapping-files.png)

## `CLUSTER BY` only sets a label

```sql
ALTER TABLE sensor_readings
CLUSTER BY (device_id, event_time, region, firmware_version);
```

It returns almost instantly, because no data is rewritten. The table history shows no files added or removed. By default, clustering is not applied to data that was already written.

It is like sticking new labels on a bookshelf without moving a single book. The files still hold every device, so the query still reads every file.

We can see clearly that nothing changed in our measurement output from the helper function:

```json
{
  "step": "1_alter_4keys",
  "label": "ALTER CLUSTER BY 4 keys, no rewrite",
  "clustering_columns": "['device_id', 'event_time', 'region', 'firmware_version']",
  "total_files": 100,
  "files_with_device_last7d_avg": 100.0,
  "files_with_device_last7d_per_device": "[100, 100, 100]",
  "optimize_files_removed": 0,
  "optimize_files_added": 0,
}
```

## `OPTIMIZE` moves the data

```python
spark.sql(f"OPTIMIZE {TABLE}")
measure("2_optimize_4keys", "Plain OPTIMIZE, 4 keys")
```

This is the step that sorts the data. In our run, the first `OPTIMIZE` removed 100 old files and wrote 66 new ones, each covering a narrow range of devices.

```json
{
  "step": "2_optimize_4keys",
  "label": "Plain OPTIMIZE, 4 keys",
  "clustering_columns": "['device_id', 'event_time', 'region', 'firmware_version']",
  "total_files": 62,
  "files_with_device_last7d_avg": 7.7,
  "files_with_device_last7d_per_device": "[8, 8, 7]",
  "optimize_files_removed": 100,
  "optimize_files_added": 62,
}
```

`OPTIMIZE ... FULL` is for later, when you change the keys. A plain `OPTIMIZE` leaves files that were already clustered under other keys alone. `FULL` checks every file and rewrites the ones that do not match the new keys. If every file already matches, it does nothing.

| Command | What it does | In our demo |
| --- | --- | --- |
| `ALTER ... CLUSTER BY` | Sets the keys, moves nothing | No files changed |
| `OPTIMIZE` | Clusters the data. The first time, it rewrites every file | 100 files removed, 66 added |
| `OPTIMIZE ... FULL` | After a key change, rewrites files that match the old keys | 66 removed, 72 added |

Running `FULL` with keys that were already applied did nothing in our demo, because every file already matched:

```python
spark.sql(f"OPTIMIZE {TABLE} FULL")
measure("3_optimize_full_4keys", "OPTIMIZE FULL, 4 keys, same keys as step 2")
```

```json
{
  "step": "3_optimize_full_4keys",
  "label": "OPTIMIZE FULL, 4 keys, same keys as step 2",
  "clustering_columns": "['device_id', 'event_time', 'region', 'firmware_version']",
  "total_files": 62,
  "files_with_device_last7d_avg": 7.7,
  "files_with_device_last7d_per_device": "[8, 8, 7]",
  "optimize_files_removed": 0,
  "optimize_files_added": 0,
}
```

## Fewer keys, better skipping

Before clustering, no file could be skipped. After clustering, here is how many files hold the device for the last 7 days:

| Clustering keys | Files holding the device | Files skipped |
| --- | --- | --- |
| `device_id`, `event_time`, `region`, `firmware_version` | 7.3 of 66 | about 59 |
| `device_id`, `event_date` | 2.3 of 72 | about 70 |
| `device_id` | 1 of 70 | 69 |

What does "7.3 of 66" mean? A query for one device needs about 7 files out of the 66 in the table, so the other roughly 59 can be skipped.

- **66** is the total number of files in the table after clustering with those four keys.
- **7.3** is how many of those files actually hold rows for the device we tested, over the last 7 days. It is an average of three test devices that needed 7, 7 and 8 files.
- Fewer is better. With one key the same query needs 1 of 70 files, so Delta skips 69.

Here is the single-key step from the demo:

```sql
ALTER TABLE sensor_readings CLUSTER BY (device_id);
OPTIMIZE sensor_readings FULL;
```

```json
{
  "step": "6_full_device_only",
  "label": "CLUSTER BY (device_id) + OPTIMIZE FULL",
  "clustering_columns": "['device_id']",
  "total_files": 69,
  "files_with_device_last7d_avg": 1.3,
  "files_with_device_last7d_per_device": "[1, 1, 2]",
  "optimize_files_removed": 69,
  "optimize_files_added": 65,
  "note": "Single key: min and max device_id per file"
}
```

After this step you can see that we have proper range of the device_id clustered per file so that now filter can do its magic and skip non needed files.

A table has one physical layout, and all the keys share it. On tables under 10 TB, [more keys can slow down a filter on a single column](https://docs.databricks.com/aws/en/delta/clustering). `region` and `firmware_version` are not in our query, but they still take a share of the layout.

So pick keys from your real filters, and start with one or two. A second key such as the date costs a little for the device filter, so add it only if you filter on date often.

## Check that it worked

```sql
-- Files that actually contain the device
SELECT COUNT(DISTINCT _metadata.file_path) AS files_with_device
FROM sensor_readings
WHERE device_id = 4217 AND event_date >= '2026-10-24';

-- What OPTIMIZE rewrote
DESCRIBE HISTORY sensor_readings;
```

If you check you `query profile` you can see that we found our device_id in one file and we have `skipped 69 files out of 70`.

`So as a rule whenever your merge or WHERE is slow see query profile and analyse how many files the query is skipping`. 

**If clustering is not set right WHERE and MERGE will first suffer.**

![Query profile: 1 file read, 69 files pruned](/posts/delta-cluster-by/1-file-skipped.png)


In the history, look at `numRemovedFiles` and `numAddedFiles` in `operationMetrics`. In the query profile, compare files read with files pruned.

## Or let Databricks pick the keys

`ALTER TABLE sensor_readings CLUSTER BY AUTO` lets [automatic liquid clustering](https://docs.databricks.com/aws/en/delta/clustering) choose keys from your query history. It needs Unity Catalog managed tables, predictive optimization, and Databricks Runtime 15.4 LTS or above. It may pick nothing if the table is small or has few frequent queries.

Use it when your workload changes a lot. Pick keys by hand when one lookup dominates, like per-device queries.

## Conclusion

1. `CLUSTER BY` sets a label. It moves no data.
2. `OPTIMIZE` moves the data. The first time it rewrites every file. After a key change, use `OPTIMIZE ... FULL`.
3. Pick keys from your real filters. One or two is a good start, because extra keys can weaken the others.

