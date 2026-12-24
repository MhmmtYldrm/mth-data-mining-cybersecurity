# MTH2526-G13 Data Mining for Cybersecurity – Term Project

## Project Title

Machine Learning-Based Intrusion Detection in CAN Bus Networks:
Analysis and Evaluation Using the Car-Hacking Dataset

## Group Members

| Name | Student Number |
|---|---|
| Khaled Alaqad | 2221251351 |
| Muhammed Enes Sabuncu | 2221251044 |
| Muhammet Usama Yıldırım | 2121251028 |
| Abdulrahman Zeineddin | 2321051355 |
| Ömer Faruk Dere | 2221251002 |

## Project Overview

This project investigates machine learning-based intrusion detection
in Controller Area Network (CAN) communication systems using the
HCRL Car-Hacking Dataset.

The objective is to detect and classify malicious CAN messages
using behavioral features and supervised machine learning models.

## Repository Structure

```text
assignment/
├── Phase1/
│   ├── reports/      Phase 1 report (PDF, IEEE format)
│   ├── code/         Exploratory data analysis notebooks
│   └── figures/      Figures used in the Phase 1 report
└── Phase2/
    ├── report/       Phase 2 report (PDF, IEEE format)
    ├── code/         Full pipeline notebook and requirements
    ├── data/         Small engineered sample dataset
    └── results/
        ├── figures/  Figures produced by the notebook
        └── tables/   Result tables (CSV) produced by the notebook
```

### Main Files of Phase 2

| File | Location | Description |
|---|---|---|
| `Phase2_Report.pdf` | `Phase2/report/` | Phase 2 report (IEEE format) |
| `CarHacking_Phase2_Final.ipynb` | `Phase2/code/` | Full pipeline: pre-processing, EDA, training, and evaluation |
| `requirements.txt` | `Phase2/code/` | Library versions used in the experiments |
| `engineered_train_sample.csv` | `Phase2/data/` | Small processed sample |
| `data_summary.csv`, `split_counts.csv` | `Phase2/results/tables/` | Dataset overview and class counts per split |
| `imbalance_comparison.csv`, `hyperparameter_tuning.csv` | `Phase2/results/tables/` | Imbalance strategies and tuning results |
| `validation_results.csv`, `test_results.csv` | `Phase2/results/tables/` | Main results of the three models |
| `test_report_*.csv`, `results_per_file.csv` | `Phase2/results/tables/` | Results per class and per recording |
| `feature_means.csv` | `Phase2/results/tables/` | Mean feature values per class (training data) |
| `*.png` | `Phase2/results/figures/` | Figures used in the report |
| `environment.txt` | `Phase2/results/` | Hardware and software used for the run |

## Dataset

The original HCRL Car-Hacking Dataset is available at:

<https://ocslab.hksecurity.net/Datasets/car-hacking-dataset>

The full dataset is not included in this repository due to its
large size.

The following five files were used:

| File | Size |
|---|---|
| DoS_dataset.csv | 181.3 MB |
| Fuzzy_dataset.csv | 189.3 MB |
| gear_dataset.csv | 219.7 MB |
| RPM_dataset.csv | 228.5 MB |
| normal_run_data.txt | 83.3 MB |

The original dataset contains 17,558,346 CAN messages.
After preprocessing and duplicate segment removal,
14,885,142 messages remained.

## Phase 1

- Dataset exploration
- Exploratory Data Analysis (EDA)
- Data quality assessment
- Literature survey
- Identification of research gaps

## Phase 2

- Data cleaning and preprocessing
- Extraction of 14 behavioral features
- Chronological training, validation, and testing splits
- Comparison of class imbalance handling strategies
- Hyperparameter tuning
- Binary and multiclass classification
- Model performance evaluation
- Feature importance analysis
- Extended literature review covering 24 peer-reviewed studies

### Pipeline Summary

- **Parsing:** a DLC-aware parser moves the label of short messages to the
  Flag column; missing payload bytes are filled with 0 and the DLC is kept.
- **Segmentation:** a gap of more than one second starts a new recording
  segment.
- **Duplicate removal:** a normal segment of 891,068 messages that appears
  in three attack files was kept only once (2,673,204 repeated messages
  removed).
- **Features:** 14 behavioral features (message characteristics, timing,
  traffic frequency, payload behavior), calculated only from the current
  and earlier messages. Raw CAN IDs, payload bytes, and timestamps are not
  model inputs.
- **Splitting:** the first continuous segment of each attack file is split
  by time into 60% training, 20% validation, and 20% testing. Later
  segments and the normal driving file are used for testing only.

| Split | Messages | Share |
|---|---:|---:|
| Training | 7,868,910 | 52.86% |
| Validation | 2,533,342 | 17.02% |
| Testing | 4,482,890 | 30.12% |

## Machine Learning Models

The following supervised classification models were evaluated:

1. Logistic Regression (SGD-based)
2. Decision Tree
3. Random Forest

## Classification Tasks

### Binary Classification

- Normal
- Attack

### Multiclass Classification

- Normal
- DoS
- Fuzzy
- Gear Spoofing
- RPM Spoofing

## Class Imbalance Handling

Four strategies were compared:

- No balancing
- Class weighting
- Random undersampling
- Random oversampling

Class weighting was selected as a compromise between attack
recall, false positive rate, and preservation of training data.

## Requirements

The experiments were run on Google Colab with the following versions:

| Software | Version |
|---|---|
| Python | 3.13.18 |
| NumPy | 2.4.6 |
| pandas | 2.2.3 |
| scikit-learn | 1.6.1 |
| Numba | 0.64.0 |
| Matplotlib | 3.10.0 |

Hardware: Intel Xeon CPU @ 2.00GHz (2 cores) and 12.7 GB of RAM. The
runtime also had a Tesla T4 GPU, but the models were trained on the CPU,
so a GPU is not required.

To install the same versions:

```bash
pip install -r assignment/Phase2/code/requirements.txt
```

## How to Run

1. Download the original dataset from the official HCRL website.

2. Create the following folder in Google Drive:

   `MyDrive/Car_Hacking_Dataset/`

3. Place all five original dataset files inside this folder.

4. Open `assignment/Phase2/code/CarHacking_Phase2_Final.ipynb` in Google Colab.

5. Connect Google Drive when prompted.

6. Run all notebook cells sequentially using **Runtime > Run all**.

7. The generated figures and CSV result tables will be saved in:

   `MyDrive/Car_Hacking_Results/`

The full experiment processes millions of CAN messages and
may require considerable memory and execution time.

## Sample Dataset

File: `assignment/Phase2/data/engineered_train_sample.csv`

A small processed sample is included to demonstrate the
structure of the engineered features.

- Number of records: 5,000
- Number of input features: 14
- Target column: Label
- Number of classes: 5
- Records per class: 1,000
- Missing values: 0
- Source: randomly selected messages from the training split (seed 42)

The sample is intentionally balanced to represent all classes.
It does not reflect the original class distribution.

The sample is provided for inspection and demonstration.
The full notebook requires the original dataset to reproduce
the reported experimental results.

## Experimental Results

Decision Tree was selected based on validation Macro F1-score.

| Task | Test Accuracy | Macro F1-score | Attack Recall | False Positive Rate |
|---|---:|---:|---:|---:|
| Binary Classification | 99.9879% | 99.9660% | 99.9662% | 0.0097% |
| Multiclass Classification | 99.9940% | 99.9724% | 99.9828% | 0.0047% |

In the multiclass task, attack recall is the share of attack messages
detected as any attack, regardless of the predicted attack type.

Test results of all three models (4,482,890 test messages):

| Task | Model | Accuracy | Macro F1 | Attack Recall | FPR | ROC-AUC |
|---|---|---:|---:|---:|---:|---:|
| Binary | Logistic Regression | 98.6403% | 96.3018% | 97.1227% | 1.1940% | 0.992894 |
| Binary | **Decision Tree** | **99.9879%** | **99.9660%** | 99.9662% | **0.0097%** | 0.999881 |
| Binary | Random Forest | 99.9867% | 99.9626% | **99.9898%** | 0.0136% | >0.999999 |
| Multiclass | Logistic Regression | 99.2246% | 97.2211% | 98.6002% | 0.7071% | 0.999588 |
| Multiclass | **Decision Tree** | **99.9940%** | **99.9724%** | 99.9828% | **0.0047%** | 0.999967 |
| Multiclass | Random Forest | 99.9876% | 99.9395% | **99.9912%** | 0.0127% | >0.999999 |

The selected binary Decision Tree produced 392 false alarms and missed
149 attack messages. In the separate normal driving recording, only 6 of
988,871 messages were classified as attacks.

Additional evaluation results, confusion matrices, ROC curves,
and feature importance visualizations are included in the
Phase 2 results directory (`assignment/Phase2/results/`).

## Limitations

- Evaluation is limited to the HCRL Car-Hacking Dataset.
- Generalization to unseen attack types was not tested.
- Real-time performance on embedded vehicle hardware was not tested.
- Only one vehicle was recorded, so performance on other vehicles is unknown.
- No feature ablation study was performed.

## Reports

The Phase 1 and Phase 2 reports are provided in PDF format
within their corresponding report directories:

- Phase 1: `assignment/Phase1/reports/CarHacking_PHASE1.pdf`
- Phase 2: `assignment/Phase2/report/Phase2_Report.pdf`

## References

- E. Seo, H. M. Song, and H. K. Kim, "GIDS: GAN based intrusion detection
  system for in-vehicle network," PST 2018, doi: 10.1109/PST.2018.8514157.
- Hacking and Countermeasure Research Lab (HCRL), Car-Hacking Dataset.
- F. Pedregosa et al., "Scikit-learn: Machine learning in Python," JMLR,
  vol. 12, pp. 2825-2830, 2011.

The full reference list is given in the Phase 2 report.

## Course Information

Course: MTH2526-G13 Data Mining for Cybersecurity

University: Fatih Sultan Mehmet Vakif University

Group: G13

Academic Year: 2026–2027