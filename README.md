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

assignment/
├── Phase1/
│   ├── report/
│   ├── code/
│   └── figures/
└── Phase2/
    ├── report/
    ├── code/
    ├── data/
    └── results/

## Dataset

The original HCRL Car-Hacking Dataset is available at:

https://ocslab.hksecurity.net/Datasets/car-hacking-dataset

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

- Python 3
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Numba

## How to Run

1. Download the original dataset from the official HCRL website.

2. Create the following folder in Google Drive:

   MyDrive/Car_Hacking_Dataset/

3. Place all five original dataset files inside this folder.

4. Open CarHacking_Phase2_Final.ipynb in Google Colab.

5. Connect Google Drive when prompted.

6. Run all notebook cells sequentially using Runtime > Run all.

7. The generated figures and CSV result tables will be saved in:

   MyDrive/Car_Hacking_Results/

The full experiment processes millions of CAN messages and
may require considerable memory and execution time.

## Sample Dataset

File: engineered_train_sample.csv

A small processed sample is included to demonstrate the
structure of the engineered features.

- Number of records: 5,000
- Number of input features: 14
- Target column: Label
- Number of classes: 5
- Records per class: 1,000
- Missing values: 0

The sample is intentionally balanced to represent all classes.
It does not reflect the original class distribution.

The sample is provided for inspection and demonstration.
The full notebook requires the original dataset to reproduce
the reported experimental results.

## Experimental Results

Decision Tree was selected based on validation Macro F1-score.

| Task | Test Accuracy | Macro F1-score |
|---|---:|---:|
| Binary Classification | 99.9879% | 99.9660% |
| Multiclass Classification | 99.9940% | 99.9724% |

Additional evaluation results, confusion matrices, ROC curves,
and feature importance visualizations are included in the
Phase 2 results directory.

## Limitations

- Evaluation is limited to the HCRL Car-Hacking Dataset.
- Generalization to unseen attack types was not tested.
- Real-time performance on embedded vehicle hardware was not tested.

## Reports

The Phase 1 and Phase 2 reports are provided in PDF format
within their corresponding report directories.

## Course Information

Course: MTH2526-G13 Data Mining for Cybersecurity

University: Fatih Sultan Mehmet Vakif University

Group: G13

Academic Year: 2026–2027
