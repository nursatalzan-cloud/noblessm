# CIC-IDS2017 Intrusion Detection: Leakage-Free Machine Learning Pipeline

![Python](https://img.shields.io/badge/Python-3.x-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-red)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Machine%20Learning-orange)
![Platform](https://img.shields.io/badge/Platform-Google%20Colab-yellow)
![Dataset](https://img.shields.io/badge/Dataset-CIC--IDS2017-green)

## 1. Project Overview

This project implements and evaluates a machine learning pipeline for network intrusion detection using the CIC-IDS2017 dataset.

The main objective is to build a reliable intrusion detection workflow while avoiding data leakage during data preparation, model training, and evaluation.

Three classification approaches are compared:

- Logistic Regression
- HistGradientBoosting
- Multi-Layer Perceptron (MLP) implemented in PyTorch

The project also includes a controlled leakage experiment to demonstrate how duplicate records and incorrect preprocessing procedures can affect evaluation results.

## 2. Project Objectives

- Audit the CIC-IDS2017 dataset and identify data quality issues.
- Clean duplicate, conflicting, missing, infinite, and invalid feature values.
- Create independent stratified training, validation, and test sets.
- Prevent preprocessing leakage by fitting transformations on training data only.
- Train and compare classical machine learning models and a neural network.
- Evaluate intrusion detection performance using appropriate metrics.
- Investigate the effect of data leakage through a naive pipeline.

## 3. Dataset

**Dataset:** CIC-IDS2017  
**Source:** Canadian Institute for Cybersecurity, University of New Brunswick.

The dataset contains network flow records collected during different benign and attack scenarios.

Original dataset statistics:

| Property | Value |
|---|---:|
| Original records | 2,830,743 |
| Original columns | 81 |
| Numeric features | 78 |
| Classes | 15 |
| CSV files | 8 |

The dataset contains benign traffic and multiple attack categories, including DoS, DDoS, PortScan, Bot, Web Attacks, Infiltration, and Heartbleed.

The dataset is not included in this repository.

### Dataset Location

Expected Google Drive directory:

```text
/content/drive/MyDrive/Deep_Learning/Assignment_1/dataset
```

Place all eight CIC-IDS2017 CSV files in this directory before executing the notebook.

## 4. Project Workflow

The project follows a structured machine learning workflow, from raw dataset auditing to model evaluation and leakage analysis.

```mermaid
flowchart TD
    A["CIC-IDS2017 Raw CSV Files"] --> B["Data Audit"]
    B --> C["Data Cleaning"]
    C --> D["Duplicate and Conflict Removal"]
    D --> E["Stratified Train / Validation / Test Split"]
    E --> F["Train-Fitted Preprocessing"]

    F --> G["Model Training"]
    G --> H["Logistic Regression"]
    G --> I["HistGradientBoosting"]
    G --> J["PyTorch MLP"]

    H --> K["Model Evaluation"]
    I --> K
    J --> K

    K --> L["Threshold Selection and Error Analysis"]
    L --> M["Data Leakage Experiment"]
```
## 5. Data Preparation

The data preparation stage includes:

1. Removing redundant feature columns.
2. Removing exact duplicate records.
3. Removing conflicting duplicate feature vectors with different labels.
4. Correcting malformed Web Attack labels.
5. Handling invalid negative values.
6. Replacing infinite values with missing values.
7. Separating features, labels, and metadata.

The `day` and `source_file` columns are retained as metadata but excluded from model inputs.

### Negative Values

The `Init_Win_bytes_forward` and `Init_Win_bytes_backward` features contain `-1` sentinel values. These are converted to missing values.

Other negative feature values are clipped to zero, with additional binary indicators preserving information about their original presence.

### Data Splitting

The cleaned dataset is divided using stratified sampling:

| Split | Percentage |
|---|---:|
| Training | 70% |
| Validation | 15% |
| Test | 15% |

The split uses `random_state=42`.

The final cleaned dataset contains 2,498,105 records:

| Split | Records |
|---|---:|
| Training | 1,748,673 |
| Validation | 374,716 |
| Test | 374,716 |

Exact feature-vector overlap between the three clean splits was checked using hashes. No overlap was found.

### Preprocessing

A Scikit-learn pipeline is used:

- Median imputation
- Variance filtering
- Standardization

The preprocessing pipeline is fitted only on the training set. Validation and test data are transformed using the fitted training pipeline.

## 6. Models

### 6.1 Logistic Regression

Logistic Regression is used as a linear baseline.

Selected configuration:

- `C = 10`
- `class_weight = balanced`
- `max_iter = 1000`

### 6.2 HistGradientBoosting

HistGradientBoosting is used as a tree-based baseline capable of learning nonlinear relationships between network flow features.

Selected configuration:

- `max_iter = 100`
- `max_leaf_nodes = 31`
- `learning_rate = 0.1`
- `class_weight = balanced`

### 6.3 Multi-Layer Perceptron

The neural network is implemented using PyTorch.

Architecture:

```text
Input Layer: 73 features
       |
Linear(73, 128)
       |
ReLU
       |
Dropout(0.3)
       |
Linear(128, 64)
       |
ReLU
       |
Dropout(0.2)
       |
Linear(64, 1)
       |
Output Logit
```

Total trainable parameters: **17,793**

Training configuration:

| Parameter | Value |
|---|---|
| Optimizer | Adam |
| Learning rate | 0.001 |
| Weight decay | 0.0001 |
| Batch size | 4096 |
| Maximum epochs | 20 |
| Early stopping patience | 4 |
| Loss function | BCEWithLogitsLoss |
| Positive class weight | 4.8759 |
| Random seeds | 42, 123, 2026 |

Class imbalance is handled using `pos_weight`, calculated from the training class distribution.

The model is trained with three random seeds to evaluate result stability.

## 7. Evaluation Methodology

The main evaluation metric is **Precision-Recall AUC (PR-AUC)** because the dataset contains imbalanced classes.

Additional metrics:

- Precision
- Recall
- F1-score
- False Positive Rate (FPR)
- ROC-AUC
- Confusion Matrix

For each model, the classification threshold is selected on the validation set by maximizing recall subject to:

```text
FPR <= 0.01
```

The selected threshold is then applied unchanged to the test set.

The test set is not used for hyperparameter selection or threshold tuning.

## 8. Experimental Results

The following values are from the recorded experiment outputs and should be checked against the final notebook before publication.

| Model | Test PR-AUC | Test F1 | Test Recall | Test FPR |
|---|---:|---:|---:|---:|
| Logistic Regression | 0.956931 | 0.852421 | 0.779257 | 0.010066 |
| HistGradientBoosting | 0.999279 | 0.980594 | 0.999984 | 0.008114 |
| MLP (seed 42) | 0.995333 | 0.958792 | 0.965047 | 0.009844 |

HistGradientBoosting achieved the highest recorded test PR-AUC and recall among the evaluated models.

The MLP was evaluated with three random seeds to examine the stability of its performance.

### Inference Performance

Inference was benchmarked on 10,000 preprocessed test samples using the CPU.

| Model | Mean inference time |
|---|---:|
| Logistic Regression | 1.366 ms |
| HistGradientBoosting | 87.622 ms |
| MLP | 4.566 ms |

The benchmark measures model inference only and excludes preprocessing and data loading.

## 9. Data Leakage Experiment

A separate naive pipeline was implemented to investigate the impact of incorrect data preparation.

The naive pipeline:

- Does not remove duplicate records.
- Fits the imputer and scaler on the full dataset.
- Uses a random stratified 70/15/15 split on raw rows.
- Uses the same HistGradientBoosting configuration as the clean pipeline.

The overlap check found that **58,676 test rows (13.8187%)** had an exact feature-vector copy in the training set.

### Clean vs Naive Results

| Metric | Clean Pipeline | Naive Pipeline |
|---|---:|---:|
| PR-AUC | 0.999279 | 0.999523 |
| ROC-AUC | 0.999950 | 0.999950 |
| Precision | 0.961942 | 0.974735 |
| Recall | 0.999984 | 0.999952 |
| F1-score | 0.980594 | 0.987183 |
| FPR | 0.008114 | 0.006358 |

The naive pipeline produced more optimistic results. However, its test set contains duplicate feature vectors from the training set and therefore does not provide an independent evaluation.

The clean pipeline is used as the more reliable performance estimate.

## 10. Reproducibility

### Environment

The experiments were conducted in Google Colab.

Recorded hardware configuration:

- Device: CPU
- CUDA: Not available
- Framework: PyTorch

### Random Seeds

```python
SEEDS = [42, 123, 2026]
```

### Execution Instructions

1. Open `Assignment_1.ipynb` in Google Colab.
2. Mount Google Drive.
3. Upload the eight CIC-IDS2017 CSV files to the expected dataset directory.
4. Install dependencies from `requirements.txt`, if necessary.
5. Execute notebook cells in order.
6. Review the generated metrics, tables, and plots.

### Split Manifest

The split manifest is saved at:

```text
results/split_manifest.npz
```

Metadata is saved at:

```text
results/split_metadata.json
```

These files document the experimental data split.

### Package Versions

Exact versions of Python and the required libraries are provided in `requirements.txt`.

## 11. Hardware and Runtime

Recorded approximate model training times:

| Model | Training time |
|---|---:|
| Logistic Regression | 93.44 s |
| HistGradientBoosting | 88.24 s |
| MLP | 496.61 s average per run |

Actual execution times may vary depending on the available Colab resources.

## 12. Limitations

- Random stratified splitting does not fully prevent near-duplicate traffic flows from related attack sessions.
- CIC-IDS2017 represents a single testbed, so results may not generalize to other network environments.
- Rare attack classes have very few test examples, limiting the reliability of class-specific conclusions.
- Known dataset labeling issues were not corrected.
- A day-based split would provide a stricter test of generalization.
- CPU inference performance may differ from GPU or production deployment environments.

## 13. Repository Structure

```text
DLC_A1_TeamName/
│
├── Assignment_1.ipynb
├── DLC_A1_Report.pdf
├── README.md
├── requirements.txt
├── split_manifest.npz
├── git_log.txt
│
└── Appendix/
    ├── Appendix_A_Screenshots.pdf
    └── Appendix_B_Contribution_AI.pdf
```

The dataset itself is not stored in the repository.

## 14. References

1. Engelen et al. (2021). Full bibliographic information is provided in the accompanying report.
2. Arp et al. (2022). Full bibliographic information is provided in the accompanying report.

For the complete methodology, detailed results, and discussion, see `DLC_A1_Report.pdf`.
