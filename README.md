# Deep Learning in Cybersecurity — Assignment 1

## Leakage-Free Data Preparation and MLP-Based Intrusion Detection

**Group:** CS-2429  
**Course:** Deep Learning in Cybersecurity (DLC)

## 1. Project Overview

This project focuses on developing and evaluating machine learning and deep learning models for network intrusion detection using the CIC-IDS2017 dataset.

The main objectives are to prepare data without information leakage, train classification models, compare their performance and investigate how data leakage affects evaluation results.

Three classification models were implemented:

- Logistic Regression
- HistGradientBoosting
- Multilayer Perceptron (MLP) using PyTorch

The project uses binary classification:

- 0 — BENIGN (normal traffic)
- 1 — Attack (malicious traffic)

## 2. Dataset

The CIC-IDS2017 dataset was obtained from the Canadian Institute for Cybersecurity.

Dataset source: [CIC-IDS2017](https://www.unb.ca/cic/datasets/ids-2017.html)

Download the `MachineLearningCSV.zip` archive and its MD5 checksum file.

Verify the archive on macOS:

```bash
md5 MachineLearningCSV.zip
cat MachineLearningCSV.md5
```

Compare the calculated checksum with the provided checksum before extracting the archive.

| Description | Value |
|---|---:|
| Original CSV files | 8 |
| Original records | 2,830,743 |
| Exact duplicates removed | 630,958 |
| Conflicting records removed | 622 |
| Remaining records | 2,199,163 |
| Final features | 62 |

The dataset is stored separately on Google Drive and is excluded from the GitHub repository.

## 3. Repository Structure

| File | Description |
|---|---|
| [task_1.ipynb](task_1.ipynb) | Data audit and dataset analysis |
| [task_2.ipynb](task_2.ipynb) | Data cleaning and leakage-free splitting |
| [task_3.ipynb](task_3.ipynb) | Classical machine learning models |
| [task_4.ipynb](task_4.ipynb) | MLP implementation and training |
| [task_5.ipynb](task_5.ipynb) | Model evaluation and error analysis |
| [task_6.ipynb](task_6.ipynb) | Data leakage experiment |
| README.md | Project documentation |

## 4. Requirements

- Python 3.10 or higher
- Google Colab
- Google Drive
- Minimum 8 GB RAM
- Recommended 16 GB RAM

### Required Libraries

- NumPy
- Pandas
- Scikit-learn
- PyTorch
- Matplotlib
- Joblib

Installation command:

```bash
pip install numpy pandas scikit-learn torch matplotlib joblib
```

To check the installed package versions, run:

```python
from importlib.metadata import version

for package in [
    "numpy", "pandas", "scikit-learn",
    "torch", "matplotlib", "joblib"
]:
    print(f"{package}=={version(package)}")
```

## 5. Google Drive Structure

Create the following directory structure in Google Drive:

```text
DLC_Asignment_1/
├── MachineLearningCVE/
│   └── 8 original CSV files
├── tasks/
│   ├── task_1.ipynb
│   ├── task_2.ipynb
│   ├── task_3.ipynb
│   ├── task_4.ipynb
│   ├── task_5.ipynb
│   └── task_6.ipynb
├── processed_data/
└── models/
```

The base directory used in the notebooks is:

```python
/content/drive/MyDrive/DLC_Asignment_1/
```

Mount Google Drive using:

```python
from google.colab import drive

drive.mount('/content/drive')
```

The `processed_data` and `models` directories are automatically created during notebook execution.

## 6. Execution Instructions

1. Download and extract the CIC-IDS2017 dataset.
2. Upload all eight CSV files to the MachineLearningCVE folder.
3. Open the notebooks in Google Colab.
4. Connect Google Drive.
5. Execute each notebook from top to bottom using Run All.
6. Run the notebooks in numerical order.

### Task 1 — Data Audit

- Load and combine eight CSV files.
- Analyze label distribution.
- Identify duplicate and conflicting records.
- Detect missing, infinite and negative values.
- Identify constant and identical columns.
- Generate the final audit table.

### Task 2 — Cleaning and Leakage-Free Splits

- Remove redundant features and Destination Port.
- Correct corrupted attack labels.
- Handle invalid numerical values.
- Remove duplicate and conflicting records.
- Create stratified training, validation and test sets.
- Apply median imputation, VarianceThreshold and StandardScaler.
- Verify zero overlap between datasets.
- Save processed datasets and the split manifest.

| Dataset | BENIGN | Attack | Total | Percentage |
|---|---:|---:|---:|---:|
| Training | 1,304,089 | 235,325 | 1,539,414 | 70% |
| Validation | 279,447 | 50,427 | 329,874 | 15% |
| Test | 279,448 | 50,427 | 329,875 | 15% |

All data-dependent preprocessing steps were fitted exclusively on the training set.

### Task 3 — Classical Baselines

Two classical machine learning models were trained.

**Logistic Regression**

- C = 10
- Class weight = balanced
- Max iterations = 1000

**HistGradientBoosting**

- Learning rate = 0.1
- Max iterations = 200
- Early stopping = False

Hyperparameters were selected using validation PR-AUC on a stratified training subsample of 200,000 records.

Final models were trained on the complete training dataset.

### Task 4 — MLP in PyTorch

The neural network was implemented using PyTorch with a custom training loop.

| Parameter | Value |
|---|---|
| Input features | 62 |
| First hidden layer | 128 |
| Second hidden layer | 64 |
| Output layer | 1 |
| Activation function | ReLU |
| Dropout | 0.3 |
| Optimizer | Adam |
| Learning rate | 0.001 |
| Weight decay | 0.0001 |
| Batch size | 4096 |
| Maximum epochs | 30 |
| Early stopping patience | 5 |
| Loss function | BCEWithLogitsLoss |
| Positive class weight | 5.5417 |
| Trainable parameters | 16,385 |

Early stopping was based on validation PR-AUC.

The model was trained using three different random seeds.

| Seed | Validation PR-AUC | Epochs | Training Time (s) |
|---|---:|---:|---:|
| 42 | 0.997840 | 30 | 1085.73 |
| 123 | 0.997837 | 30 | 1078.07 |
| 2024 | 0.997731 | 27 | 965.79 |

- Mean PR-AUC = 0.997803
- Standard deviation = 0.00006227
- Total training time = 3129.59 seconds
- Inference time per 10,000 flows = 24.91 ms

### Task 5 — Evaluation and Error Analysis

Decision thresholds were selected by maximizing the F1-score on the validation dataset.

| Model | Selected Threshold |
|---|---:|
| Logistic Regression | 0.593490 |
| HistGradientBoosting | 0.512732 |
| MLP | 0.721902 |

The held-out test dataset was used for final evaluation.

Evaluation included:

- PR-AUC
- F1-score
- Precision
- Recall
- False Positive Rate
- ROC-AUC
- Confusion Matrix
- Per-attack recall
- Analysis of ten misclassified flows
- Daily false alarm estimation

### Task 6 — Leakage Experiment

A deliberately naive preprocessing pipeline was implemented to investigate data leakage.

The experiment included:

- Keeping duplicate records.
- Fitting preprocessing on the complete dataset.
- Randomly splitting the original records.
- Training HistGradientBoosting with the same hyperparameters.
- Comparing clean and naive evaluation results.

## 7. Final Model Performance

| Model | PR-AUC | F1 | Precision | Recall | FPR | ROC-AUC |
|---|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 0.973317 | 0.928172 | 0.904247 | 0.953398 | 0.018218 | 0.993360 |
| HistGradientBoosting | 0.996083 | 0.997064 | 0.997341 | 0.996787 | 0.000480 | 0.999798 |
| MLP | 0.997904 | 0.983127 | 0.983527 | 0.982728 | 0.002970 | 0.999546 |

PR-AUC was calculated using Average Precision.

The MLP achieved the highest PR-AUC, while HistGradientBoosting achieved the highest F1-score and the lowest false positive rate.

## 8. Data Leakage Results

| Metric | Clean Pipeline | Naive Pipeline |
|---|---:|---:|
| Test records | 329,875 | 424,612 |
| Overlapping test records | 0 | 103,775 |
| Data overlap | 0% | 24.44% |
| PR-AUC | 0.996083 | 0.997296 |
| F1-score | 0.997064 | 0.996828 |
| Precision | 0.997341 | 0.996061 |
| Recall | 0.996787 | 0.997597 |
| FPR | 0.000480 | 0.000968 |
| ROC-AUC | 0.999798 | 0.999833 |

The naive pipeline contained 103,775 test records with matching training feature vectors.

The experiment demonstrated that data leakage can produce misleading performance estimates. Differences in dataset size and composition also affected the comparison.

## 9. Reproducibility

The following random seeds were used:

| Component | Random Seed |
|---|---|
| Train/Validation/Test Split | 42 |
| Scikit-learn | 42 |
| NumPy | 42, 123, 2024 |
| PyTorch | 42, 123, 2024 |

The split manifest, preprocessing pipeline and trained models are saved in Google Drive.

### Hardware and Expected Runtime

- Environment: Google Colab
- MLP training device: CPU
- Estimated total execution time: 1–2 hours

| Model | Training Time | Test Inference Time |
|---|---:|---:|
| Logistic Regression | 183.15 s | 0.77 s |
| HistGradientBoosting | 129.90 s | 11.59 s |
| MLP (Seed 42) | 1085.73 s | 0.74 s |

Inference times refer to the complete clean test dataset of 329,875 records.

Execution time may vary depending on available hardware and Google Colab resources.

## 10. Conclusion

The project demonstrated the importance of proper data preparation, independent dataset splitting and reliable evaluation in cybersecurity applications.

The MLP achieved the highest PR-AUC of 0.997904. HistGradientBoosting demonstrated strong performance with lower training costs and fewer false alarms.

The leakage experiment highlighted the importance of duplicate removal and training-only preprocessing for reliable model evaluation.

## 11. References

- [CIC-IDS2017 Dataset](https://www.unb.ca/cic/datasets/ids-2017.html)
- [PyTorch Documentation](https://pytorch.org/docs/stable/index.html)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- Arp et al. (2022). Dos and Don'ts of Machine Learning in Computer Security. USENIX Security.
