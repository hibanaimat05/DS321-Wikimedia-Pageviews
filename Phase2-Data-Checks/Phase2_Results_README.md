# DS321 Big Data Project
## Phase 2 – Data Checks and Timings

### 1. Project Overview

This phase validates the prepared Wikimedia Pageviews samples,
checks data quality, verifies Spark outputs, and compares
Pandas and Spark execution performance.

### 2. Execution Environment

- Environment: Not recorded
- CPU: Not recorded
- CPU Cores: Not recorded
- RAM: Not recorded
- Spark Version: Not recorded
- Shuffle Partitions: Not recorded
- Warm-up Runs: Not recorded
- Timed Runs: Not recorded

### 3. Sample Data Quality Results

| Sample | Rows | Expected_Rows | Row_Count_Check | Columns | Null_Cells | Duplicate_Rows | Pageviews_Column | Null_Pageviews | Non_Positive_Pageviews | Size_MB |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 100K | 100000 | 100000 | PASS | 3 | 0 | 0 | pageviews | 0 | 0 | 1.31 |
| 1M | 1000000 | 1000000 | PASS | 3 | 0 | 0 | pageviews | 0 | 0 | 13.09 |

### 4. Sample IDs Validation

| File | Rows | Expected_Rows | Unique_IDs | Null_IDs | Duplicate_IDs | Status |
| --- | --- | --- | --- | --- | --- | --- |
| sample_100K_ids.parquet | 100000 | 100000 | 100000 | 0 | 0 | PASS |
| sample_1M_ids.parquet | 1000000 | 1000000 | 1000000 | 0 | 0 | PASS |

### 5. SHA256 Checksum Verification

| File | Actual_SHA256 | Expected_SHA256 | Status |
| --- | --- | --- | --- |
| sample_100K.parquet | ce55af8b0dd5174f4f2548cef9008ff17d413ae9d7e0ce39a1adc0463b080c29 | ce55af8b0dd5174f4f2548cef9008ff17d413ae9d7e0ce39a1adc0463b080c29 | MATCH |
| sample_1M.parquet | dd0370a2044d6b844f7fd7671d036c42cce8e460ac66b031aeea17538174dcca | dd0370a2044d6b844f7fd7671d036c42cce8e460ac66b031aeea17538174dcca | MATCH |
| sample_100K_ids.parquet | b186ee0a222f5fba0c7e54503edbbde048a39ba6c604f12df4fbd8d68a3778b5 | b186ee0a222f5fba0c7e54503edbbde048a39ba6c604f12df4fbd8d68a3778b5 | MATCH |
| sample_1M_ids.parquet | 2ab7077e0a677230a81ce5d1d15474b4d7b6d9b345da77057694f0d5f2d7eedf | 2ab7077e0a677230a81ce5d1d15474b4d7b6d9b345da77057694f0d5f2d7eedf | MATCH |

A MATCH status indicates that the independently calculated
SHA256 value matches the corresponding manifest value.
Other statuses are reported without assuming successful verification.

### 6. Spark Output Validation

| Sample | spark_rows | spark_total_pageviews | null_cells |
| --- | --- | --- | --- |
| 100K | 100000 | 2753948 | 0 |
| 1M | 1000000 | 27306365 | 0 |

### 7. Pandas vs Spark Results

| Sample | Results_match | Total_groups | Total_pageviews | Tolerance | spark_rows | spark_total_pageviews | null_cells |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 100K | True | 100000 | 2753948 | 1e-06 | 100000 | 2753948 | 0 |
| 1M | True | 1000000 | 27306365 | 1e-06 | 1000000 | 27306365 | 0 |

### 8. Performance Benchmark Results

| Sample | Tool | runs | median_s | mean_s | fastest_s | slowest_s |
| --- | --- | --- | --- | --- | --- | --- |
| 100K | Pandas | 3 | 0.3994371919998229 | 0.3629388869999275 | 0.2465481539998109 | 0.4428313150001486 |
| 100K | Spark | 3 | 2.4097407920003207 | 2.249869533333367 | 1.7005284420001772 | 2.639339365999604 |
| 1M | Pandas | 3 | 3.8900311679999504 | 3.849338170666821 | 3.7645909720004056 | 3.893392372000108 |
| 1M | Spark | 3 | 14.890361730000222 | 16.668021384000138 | 13.845420452000326 | 21.26828196999986 |

### 9. Performance Analysis

- For 100K, Pandas was approximately 6.03 times faster than Spark.- For 1M, Pandas was approximately 3.83 times faster than Spark.

### 10. File Audit

| file | status | path |
| --- | --- | --- |
| sample_100K.parquet | FOUND | /content/drive/MyDrive/DS321_Member2/sample_100K.parquet |
| sample_1M.parquet | FOUND | /content/drive/MyDrive/DS321_Member2/sample_1M.parquet |
| sample_100K_ids.parquet | FOUND | /content/drive/MyDrive/DS321_Member2/sample_100K_ids.parquet |
| sample_1M_ids.parquet | FOUND | /content/drive/MyDrive/DS321_Member2/sample_1M_ids.parquet |
| spark_results_100K.parquet | MISSING |  |
| spark_results_1M.parquet | MISSING |  |
| benchmark_timings.csv | MISSING |  |
| performance_summary.csv | MISSING |  |
| pandas_spark_comparison.csv | MISSING |  |
| sample_checksums.csv | FOUND | /content/drive/MyDrive/DS321_Member2/checksums.csv |
| spark_metadata.json | MISSING |  |

Audit note: The following input files were not found during the audit: spark_results_100K.parquet, spark_results_1M.parquet, benchmark_timings.csv, performance_summary.csv, pandas_spark_comparison.csv, spark_metadata.json

Important: If raw Spark or benchmark input files are missing,
previously saved comparison outputs must not be treated as
independently revalidated in the current run.

### 11. Reproducibility

- Sample files are stored separately in Google Drive.
- The original Parquet samples are not duplicated in this ZIP.
- CSV result tables and the performance chart are included
  in the results folder.
- SHA256 verification is calculated from the available source files.

### 12. Results Summary

This report presents the available measured results from
## Google Drive Sample Files

The sample Parquet files are hosted on Google Drive due to their large file sizes.

| File | Google Drive Link |
|---|---|
| sample_100K.parquet | [Open File](https://drive.google.com/file/d/1HnTQLFhCCtlvuXtabaj7JQVBCEMOOvrc/view?usp=drive_link) |
| sample_100K_ids.parquet | [Open File](https://drive.google.com/file/d/1wape506QC69G366sCZPnALxCgtHSdqce/view?usp=drive_link) |
| sample_1M.parquet | [Open File](https://drive.google.com/file/d/15am3x_rIWAIgLSuPVISyR5eFolzAXeh_/view?usp=drive_link) |
| sample_1M_ids.parquet | [Open File](https://drive.google.com/file/d/1S3oMWQgD2fDwwZKq_HHFryryZ7CN_9cB/view?usp=drive_link) |

**Access Permission:** Anyone with the link – Viewer.

These files are stored separately from the GitHub repository to avoid uploading large Parquet datasets directly to GitHub.
the Phase 2 validation and benchmarking process.
Missing or unverified results are explicitly identified
rather than replaced with estimated values.
