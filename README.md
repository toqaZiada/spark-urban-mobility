# 🚕 Spark Urban Mobility Case Study

**What drives tipping in NYC yellow taxis, and which trips are anomalous?**

Ten analytical queries over **2.96 million** NYC TLC yellow-taxi trips (January 2024), each implemented three times — with the **RDD API**, the **DataFrame API** and **Spark SQL** — then compared on Catalyst execution plans and performance metrics. Includes join, caching, partitioning, file-format and scalability experiments.

> Big Data Analytics · Mini Project 1 — Mazen Basha & Toqa Hassan
> 📄 Full report: [Spark_Urban_Mobility_Report.pdf](Spark_Urban_Mobility_Report.pdf)

![PySpark](https://img.shields.io/badge/PySpark-3.5-E25A1C?logo=apachespark&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.9-3776AB?logo=python&logoColor=white)
![Java](https://img.shields.io/badge/OpenJDK-17-orange)

## 🔑 Key results

- **Identical results in all three APIs** — verified automatically for 22 query/variant combinations.
- **DataFrame & Spark SQL are 23–52× faster than RDDs** — same physical plan for 9/10 queries, running in the JVM on Tungsten.
- **Broadcast join vs sort-merge (Q05):** 0.12 MB shuffled instead of 182 MB, 70 MB memory instead of 1.03 GB, **2.3× faster**.
- **Caching:** 8× faster for DataFrames, 72× for RDDs. **Partition pruning** cut bytes read by 9.5×. **Parquet** is 4.4× smaller than CSV and read ~30× fewer bytes.
- **Scalability:** 1 → 8 cores gives 2.9–3.3× for DataFrame/SQL; RDDs plateau after 4 cores.

## 💡 Insights

- Card riders tip **25.4%** of the fare on average. Short evening-rush trips (<1 mi) tip most (**34.7%**); trips >20 mi tip least (~17%).
- Weekend evenings beat weekday mornings by 6 points; Manhattan-internal trips tip 26%.
- **67,057 trips (2.26%)** break at least one plausibility rule (negative amounts, zero-distance trips with $20+ fares, impossible speeds). A z-score detector flags 0.7–3.5% of trips per vendor/payment segment.

## 🧮 Queries

| # | Feature | Question |
|---|---------|----------|
| Q01 | Complex filtering | Rule-based anomalous trips |
| Q02 | Aggregations | SUM/AVG/COUNT/MAX/MIN by payment type |
| Q03 | Multi-attribute grouping | Tip % by hour × weekend |
| Q04 | Sorting & ranking | Top-20 pickup/dropoff pairs |
| Q05 | Join optimisation #1 | Tip % by pickup × dropoff borough |
| Q06 | Join #2 + window rank | Top-5 zones per borough |
| Q07 | Window functions | Moving average, cumulative sum, rank |
| Q08 | Nested queries | IN-subquery and scalar subquery |
| Q09 | Statistical anomalies | Z-score with window aggregates |
| Q10 | Tip drivers | Distance × time × weekend, DENSE_RANK |

## 📂 Structure

```
scripts/        setup_mac.sh, run_all.sh, run_scalability.sh, env.sh
src/common.py   shared features, cleaning rules, metrics collection
src/rdd/        q01–q10 RDD implementations
src/df/         q01–q10 DataFrame implementations
src/sql/        q01–q10 Spark SQL implementations
src/experiments join_broadcast_vs_sortmerge, caching, partition_pruning, csv_vs_parquet
prepare_data.py builds data/trips_parquet, data/trips_by_date, data/trips_csv
```

## 📊 Dataset

[NYC TLC Yellow Taxi Trip Records](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page), January 2024 — 2,964,624 rows × 19 columns, plus the 265-zone Taxi Zone Lookup.
