# COMP 644 — Spark on Dataproc: Scalability Group Project

### Team (AAA - Group 1)
- Jean Paul Collazo
- Janeth Garcia Rodriguez
- Daniel Graham

### Environment:
* Project `comp644`, cluster `comp644-x86` (us-east4 / us-east4-b).
* Master: n2-standard-4. Workers: n1-standard-2 (2 to start for run A, 1 for run B, and 5 for run D).
* Image 2.2-debian12 with JupyterLab, and 80 GB pd-balanced disks.
* Notebooks and CSVs are in bucket `gs://dataproc-staging-us-east4-1043833284668-thugzcea/notebooks/jupyter/` (`supporttickets_100MB/500MB/1GB/2GB/5GB.csv`).
* `01_dataproc_experiments_run*` notebooks checks the cluster and input files, runs and times the workloads, appends everything to `results/all_results` from runs using JupyterLab on cluster `comp644-x86`.
* CSV data is based on structure provided in `COMP644-Data.xlsx` which is a data structure comprised of synthesized support ticket data for a fictitious company.

### Source Files
| File |  Purpose |
|---|---|
| `01_dataproc_experiments_runA.ipynb` | Experiment I - run A (100MB/500MB/1GB/2GB/5GB each on 1 driver / 2 worker nodes)|
| `01_dataproc_experiments_runB.ipynb` | Experiment II - run B (2GB on 1 driver / 1 worker node to establish baseline)|
| `01_dataproc_experiments_runD.ipynb` | Experiment III - run D (2GB on 1 driver / 5 worker nodes)|
| `02_local_analysis.ipynb` | from `all_results.json`: raw timing table, summary tables, the 5 graphs, configuration & cost table |

### Input Files
| File Name | Link (OneDrive) |
|---|---|
| `supporttickets_100MB.csv` | https://1drv.ms/x/c/3E767F42952773CA/IQD8vqP5-DC-R6hFbLqFUB82Ad6Cyn3qJmNr5aho3Y9fIsg?e=fmEPnG |
| `supporttickets_500MB.csv` | https://1drv.ms/x/c/3E767F42952773CA/IQC3QjZUaeqCQaiINy9JK3CgAX73PfkVj5e1MfH58Gug_EE?e=h2PboY |
| `supporttickets_1GB.csv` | https://1drv.ms/x/c/3E767F42952773CA/IQD553yE2-6SRbEgeTq1pp21AacWxXIhv3atk03KRvxG6uQ?e=Lz1aB1 |
| `supporttickets_2GB.csv` | https://1drv.ms/x/c/3E767F42952773CA/IQB_m8A1r2gbRI0tLIXGwDnAAYuyQg73D_4CddqjMwZhiKc?e=tWccj5 |
| `supporttickets_5GB.csv` | https://1drv.ms/x/c/3E767F42952773CA/IQB7MhkZHKCGQZ-rvrXrQlBJAZtBIjtpWNc62QVkSnyR_Ac?e=vC7CKS |

### Cost model (stored with every run)
* VMs: n2-standard-4 at $0.2188/h and n1-standard-2 at $0.107/h (us-east4, on-demand).
* Dataproc fee: $0.01 per vCPU-hour.
* Disks: pd-balanced at $0.11/GB-month.
* Totals: about **$0.42/h** with 1 worker, **$0.56/h** with 2, and **$0.98/h** with 5.
