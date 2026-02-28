# DVC Lab: Data Version Control with Google Cloud Storage

**Author:** Akshatt  
**Course:** MLOps - Northeastern University

## Overview

This lab demonstrates **Data Version Control (DVC)** for versioning ML datasets using **Google Cloud Storage (GCS)** as remote storage.

## Modifications from Original Lab

| Original Lab | This Lab |
|--------------|----------|
| Credit Card dataset (CC_GENERAL.csv) | **Online Shoppers Intent** dataset |
| Basic setup | **Full GCS bucket + service account setup** |
| Single version | **Multiple versions + rollback demo** |

## Dataset

**Online Shoppers Purchasing Intention Dataset**
- Source: UCI Machine Learning Repository
- 12,330 sessions, 18 features
- Target: Revenue (purchase prediction)

## Project Structure
```
dvc_lab_gcp/
├── .dvc/
│   └── config              # DVC remote configuration (GCS)
├── data/
│   ├── online_shoppers.csv      # Dataset (tracked by DVC)
│   ├── online_shoppers.csv.dvc  # DVC tracking file
│   └── .gitignore
├── gcp-key.json            # GCP service account key (DO NOT COMMIT)
├── .gitignore
├── .dvcignore
└── README.md
```

## GCS Setup Instructions

### 1. Create GCP Bucket
1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Navigate to **Cloud Storage** → **Buckets** → **Create Bucket**
3. Name: `mlops-dvc-akshatt-2026`
4. Region: `us-east1`

### 2. Create Service Account
1. Go to **IAM & Admin** → **Service Accounts**
2. Create new service account with **Storage Admin** role
3. Generate JSON key and download

### 3. Configure DVC
```bash
dvc remote add -d myremote gs://mlops-dvc-akshatt-2026
dvc remote modify myremote credentialpath gcp-key.json
```

## DVC Commands Used

| Command | Description |
|---------|-------------|
| `dvc init` | Initialize DVC in repository |
| `dvc remote add -d myremote gs://BUCKET` | Set GCS as remote |
| `dvc remote modify myremote credentialpath KEY.json` | Set credentials |
| `dvc add data/online_shoppers.csv` | Track dataset with DVC |
| `dvc push` | Push data to GCS |
| `dvc pull` | Pull data from GCS |
| `dvc checkout` | Restore data version matching Git commit |

## Version History

1. **v1 (Initial):** Full dataset - 12,331 rows
2. **v2 (Cleaned):** Removed first 1000 rows - 11,331 rows

## Rollback Demo
```bash
# View commits
git log --oneline

# Rollback to v1
git checkout <commit-hash> data/online_shoppers.csv.dvc
dvc checkout

# Verify
wc -l data/online_shoppers.csv  # Should show 12,331

# Return to latest
git checkout main data/online_shoppers.csv.dvc
dvc checkout
```

## References

- [DVC Documentation](https://dvc.org/doc)
- [Original Lab](https://github.com/raminmohammadi/MLOps/tree/main/Labs/Data_Labs/DVC_Labs/Lab_1)
- [Online Shoppers Dataset](https://archive.ics.uci.edu/ml/datasets/Online+Shoppers+Purchasing+Intention+Dataset)
