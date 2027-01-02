# DS321 – Big Data Project: Wikimedia Pageviews Analysis

**Jordan University of Science and Technology**  
**Section:** 1  
**Phase 3 submission:** 2 January 2027

## 1. Project overview and data source

The project helps Wikipedia content editors and readership analysts select five pages for monitoring based on their daily readership. We compare two page-ranking rules, benchmark the same report in Pandas and Apache Spark, and validate a MongoDB implementation using a sample of 10,000 real records.

- **Source:** [Wikimedia hourly Pageviews archive](https://dumps.wikimedia.org/other/pageviews/2026/2026-11/)
- **Documentation:** [Wikimedia Pageviews technical documentation](https://wikitech.wikimedia.org/wiki/Analytics/Data/Pageviews)
- **Scope:** English Wikipedia (desktop and mobile, project codes `en` and `en.m`).
- **Data period:** 1–5 November 2026, five complete UTC days. The downloaded hourly filenames range from `pageviews-20261101-010000.gz` to `pageviews-20261106-000000.gz` because each filename identifies the end of its hour.
- **Measure:** pageviews per page per UTC day, calculated by summing the hourly pageview counts. A prepared daily record contains `date`, `title`, and `pageviews`; within English Wikipedia, the combination of date and title identifies the daily record.

[Phase 1 proposal](Phase1-Proposal/Project%20Proposal%20%20%281%29.pdf)

## 2. Phase 2 – Data checks and timings

The preparation and quality checks identified all 120 expected hourly files. The English Wikipedia daily dataset contains 33,774,421 unique date–title records with 961,805,179 total pageviews. The calendar join preserved all 33,774,421 rows; the two saved loads had matching records, counts, and totals. A reproducible 100,000-row sample was selected from the 1,000,000-row sample. Both samples have unique IDs, no missing cells or duplicate records, and matching saved checksums.

### Results and comparison

| Sample | Input rows | Groups | Total pageviews | Pandas median (s) | Spark median (s) |
|---|---:|---:|---:|---:|---:|
| 100K | 100,000 | 100,000 | 2,753,948 | 0.399 | 2.410 |
| 1M | 1,000,000 | 1,000,000 | 27,306,365 | 3.890 | 14.890 |

Both tools read the same Parquet samples, filtered for positive pageviews, grouped by date and title, and calculated row counts and total pageviews. Groups and counts matched exactly; totals matched within an absolute tolerance of 0.000001. Each sample used one warm-up run and three timed runs per tool, alternating the tool order. Spark used four shuffle partitions for both samples, with no explicit caching.

Pandas was faster at both sample sizes on the recorded Colab environment, likely because Spark's scheduling and shuffle overhead outweighed its benefits at these sizes. As the sample increased tenfold, the median runtime grew about 9.74 times for Pandas and 6.18 times for Spark.

**Evidence:** [Phase 2 results documentation](Phase2-Data-Checks/Phase2_Results_README.md), [raw timings, Spark metadata and results](Phase2-Data-Checks/Member4_Spark_Results.zip), and [final tables and performance chart](Phase2-Data-Checks/Phase2_Final_Submission_Final.zip).

## 3. Phase 3 – Part A: Ranking

Ten eligible pages were selected from the full English Wikipedia daily dataset using known values in Periods 1–3. The same candidate list is used for both rules. The list was fixed before evaluating Period 4.

- **Rule A (Most Recent):** rank by pageviews on 3 November 2026.
- **Rule B (Three-Period Average):** rank by mean pageviews over 1–3 November 2026.
- Both rules rank in descending order, breaking ties by ascending page title, and select five pages.
- **Evaluation:** Period 4 (4 November 2026). Score = 100 × Period 4 views of the five selected pages ÷ Period 4 views of all ten eligible pages.

### Ranking and final scores

| Rule | Rank 1 | Rank 2 | Rank 3 | Rank 4 | Rank 5 | Selected views | All eligible views | Score |
|---|---|---|---|---|---|---:|---:|---:|
| A | Main_Page | Special:Search | Wikipedia:Featured_pictures | .xxx | Haley_Stevens | 6,272,969 | 6,381,221 | 98.30% |
| B | Main_Page | Special:Search | Wikipedia:Featured_pictures | Haley_Stevens | .xxx | 6,272,969 | 6,381,221 | 98.30% |

Both rules selected the same five pages, differing only in the order of fourth and fifth place. Consequently, both captured the same share of the eligible pages' readership. Our original prediction that Rule B would perform better was not supported by the Period 4 results. No single rule won this evaluation.

**Evidence:** [Rule A notebook](Phase3-Ranking-MongoDB/Phase3_Member1_Rule_A.ipynb), [Rule A CSV results](Phase3-Ranking-MongoDB/Phase3_Rule_A_Final.zip), [Rule B notebook and comparison](Phase3-Ranking-MongoDB/Phase3_Member2_Rule_B.ipynb), [Rule B CSV results](Phase3-Ranking-MongoDB/Phase3_Rule_B_Final.zip).

## 4. Phase 3 – Part B: MongoDB

A reproducibly selected sample of 10,000 real daily records from the Phase 2 1M sample was exported as CSV and JSON. The sample contains 10,000 unique integer `sample_id` values. Each record also keeps the original daily key (date and page title) and pageview count. MongoDB contains one collection, `wikimedia.pageviews`, distributed across two shards using a hashed `sample_id` shard key.

### Data and CRUD checks

- The saved 10K CSV and JSON contain the same records.
- The MongoDB report records 10,000 documents, 10,000 distinct sample IDs, and no missing or duplicate IDs.
- The `compare_spark.py` script checks source and MongoDB IDs and complete rows in both directions using Spark.
- CRUD evidence shows insertion of a labelled test record (`sample_id: 10001`), a successful read of 25 pageviews, update to 50 pageviews, a second read confirming the update, and deletion followed by a null result. The reported shard counts sum to the original 10,000 records.

The complete terminal output for the cross-system ID comparison and an explicit collection count after CRUD should be attached if not already included in the submitted evidence.

### Spark and MongoDB filtered aggregation

Both systems applied the same filter (`pageviews >= 100`) and grouped the records by UTC date.

| UTC date | Matching records | Total pageviews |
|---|---:|---:|
| 2026-11-01 | 71 | 72,881 |
| 2026-11-02 | 71 | 86,952 |
| 2026-11-03 | 60 | 26,828 |
| 2026-11-04 | 81 | 36,409 |
| 2026-11-05 | 84 | 36,209 |
| **Total** | **367** | **259,279** |

The saved aggregation output reports zero differing rows in either direction, confirming that both tools produced matching filtered daily aggregates.

| Shard | Records | Share |
|---|---:|---:|
| shard1RS | 5,007 | 50.07% |
| shard2RS | 4,993 | 49.93% |
| **Total** | **10,000** | **100.00%** |

Both shards contain records and their counts add up to 10,000. The hashed key distributed the sample almost evenly.

**Evidence:** [10K sample preparation](Phase3-Ranking-MongoDB/Member3_Pageviews_10K_Preparation.ipynb), [MongoDB setup, data and report](Phase3-Ranking-MongoDB/Anas_Member3_Final_Submission.zip), [CRUD screenshots](Phase3-Ranking-MongoDB/rama_MongoDB.rar), [aggregation, shard checks, scripts and results](Phase3-Ranking-MongoDB/Boshra_Fayez_Abu_Rass.zip).

## 5. Software and execution environment

| Component | Recorded implementation |
|---|---|
| Phase 2 analysis environment | Google Colab, Linux |
| CPU | Intel Xeon CPU @ 2.20 GHz, 2 cores |
| RAM | 12.67 GB |
| Python | 3.13.18 |
| Pandas | 2.2.3 |
| PySpark | 4.2.1 |
| PyArrow | 23.0.1 |
| Data preparation | Python and DuckDB (version not recorded in the supplied output) |
| MongoDB | Docker image `mongo:7.0` |
| Phase 3 Spark image | `apache/spark:3.5.3` |
| MongoDB Spark Connector | 10.4.0 (Scala 2.12) |
| MongoDB host | Windows with Docker; CPU model, core count and RAM were not recorded in the available evidence. |

The Phase 2 versions and hardware are recorded in `spark_metadata.json` within [Member4_Spark_Results.zip](Phase2-Data-Checks/Member4_Spark_Results.zip). The Phase 3 versions are specified in the Docker Compose and PowerShell scripts in the Part B archive.

## 6. How to reproduce the results

1. Clone or download [this repository](https://github.com/hibanaimat05/DS321-Wikimedia-Pageviews).
2. Open [DS321Data_Preparation.ipynb](Phase2-Data-Checks/DS321Data_Preparation.ipynb) in Colab. Download the hourly files and generate the daily Parquet dataset. Then run [Member2_Data_Quality_Checks.ipynb](Phase2-Data-Checks/Member2_Data_Quality_Checks.ipynb) to produce `enwiki_daily.parquet`, both Phase 2 samples and their ID files.
3. To reproduce the benchmark without downloading and processing all hourly data again, download the saved samples and ID files from Google Drive using the links below. Make them available in the notebook's configured input directory (or adjust the file paths). Run [Member3_Pandas_Analysis.ipynb](Phase2-Data-Checks/Member3_Pandas_Analysis.ipynb) and [Member4_Spark_Analysis.ipynb](Phase2-Data-Checks/Member4_Spark_Analysis.ipynb). The Spark notebook performs the paired benchmark; run all its cells for the same environment, data, filters and timing procedure.
4. Run the Rule A notebook using the full daily dataset, then extract the generated Rule A result ZIP and run the Rule B notebook using its eligible candidate list and Period 4 values. The repository also contains both saved result ZIPs.
5. For MongoDB, extract [Boshra_Fayez_Abu_Rass.zip](Phase3-Ranking-MongoDB/Boshra_Fayez_Abu_Rass.zip). It contains the same 10K CSV and JSON files as the data-preparation submission, the Docker Compose configuration, and the scripts. With Docker running on a dedicated local project environment, open PowerShell in the extracted `Boshra_PartB` directory and run `./run_all.ps1`. The script initializes the cluster, loads the dataset if necessary, runs ID matching and filtered aggregation, then checks shard counts. Note that the cluster setup can replace the project collection if it is not in the expected state; do not point it at a production database. Check the terminal transcript and the included `results/run_output_excerpt.txt`. See the CRUD screenshots for the separate CRUD demonstration.

### Prepared Phase 2 samples

| File | Download |
|---|---|
| sample_100K.parquet | [Google Drive](https://drive.google.com/file/d/1HnTQLFhCCtlvuXtabaj7JQVBCEMOOvrc/view) |
| sample_100K_ids.parquet | [Google Drive](https://drive.google.com/file/d/1wape506QC69G366sCZPnALxCgtHSdqce/view) |
| sample_1M.parquet | [Google Drive](https://drive.google.com/file/d/15am3x_rIWAIgLSuPVISyR5eFolzAXeh_/view) |
| sample_1M_ids.parquet | [Google Drive](https://drive.google.com/file/d/1S3oMWQgD2fDwwZKq_HHFryryZ7CN_9cB/view) |

## 7. Team contributions

| Member | Phase 2 responsibility | Phase 3 responsibility | Evidence location |
|---|---|---|---|
| Hiba Al Naimat | Data preparation | Rule A ranking, candidate selection and scoring | [Data preparation](Phase2-Data-Checks/DS321Data_Preparation.ipynb); [Rule A](Phase3-Ranking-MongoDB/Phase3_Member1_Rule_A.ipynb) |
| Batool Abualhayja'a | Data quality checks, join validation, reload checks and sampling | Rule B ranking and comparison with Rule A | [Data quality](Phase2-Data-Checks/Member2_Data_Quality_Checks.ipynb); [Rule B](Phase3-Ranking-MongoDB/Phase3_Member2_Rule_B.ipynb) |
| Anas Alhabashi | Pandas analysis | 10K sample preparation, MongoDB setup, loading and ID validation | [Pandas](Phase2-Data-Checks/Member3_Pandas_Analysis.ipynb); [MongoDB submission](Phase3-Ranking-MongoDB/Anas_Member3_Final_Submission.zip) |
| Rama Samara | Spark analysis and performance comparison | CRUD demonstration | [Spark](Phase2-Data-Checks/Member4_Spark_Analysis.ipynb); [CRUD evidence](Phase3-Ranking-MongoDB/rama_MongoDB.rar) |
| Bushra Abu Ras | Final results validation, tables and performance chart | Filtered aggregation and shard counts | [Final results](Phase2-Data-Checks/Member5_Results_Final%20%281%29.zip); [Part B scripts and output](Phase3-Ranking-MongoDB/Boshra_Fayez_Abu_Rass.zip) |

## Conclusion

The project demonstrates daily Wikipedia pageview analysis, reproducible sampling, consistent Pandas/Spark results, two comparable ranking rules, and matching Spark/MongoDB filtered aggregations. In Period 4, the ranking rules tied at 98.30%, while the Phase 2 benchmark showed lower runtimes for Pandas in the tested environment. The MongoDB hashed shard key distributed the 10,000-record sample nearly evenly across the two shards.
