# Phase 2 – Machine Learning-Based Intrusion Detection on the Car-Hacking Dataset

MTH2526-G13 Data Mining for Cybersecurity – Term Project, Phase 2

This phase builds on the exploratory analysis and literature survey of Phase 1. It covers pre-processing,
feature engineering, class imbalance handling, and the training and evaluation of Logistic Regression,
Decision Tree and Random Forest classifiers. The task is **binary** (normal vs. attack) and **multiclass**
(Normal, DoS, Fuzzy, Gear, RPM) intrusion detection on CAN bus traffic.

The full report is in [`report/Phase2_Report.pdf`](report/Phase2_Report.pdf).

## Folder structure

```
Phase2/
├── code/
│   ├── CarHacking_Phase2_Final.ipynb   complete pipeline (Google Colab), with saved outputs
│   └── requirements.txt                library versions used for the results
├── data/
│   └── engineered_train_sample.csv     sample of the engineered training data (see below)
├── report/
│   └── Phase2_Report.pdf               Phase 2 report (IEEE format)
├── results/
│   ├── figures/                        all figures produced by the notebook
│   ├── tables/                         all result tables (CSV) produced by the notebook
│   └── environment.txt                 hardware and software used for the run
└── README.md
```

## Dataset

The full HCRL Car-Hacking Dataset is not included because each attack file exceeds GitHub's
100 MB file size limit. It can be downloaded from the official HCRL website:
https://ocslab.hksecurity.net/Datasets/car-hacking-dataset

All five files were used without subsampling: `DoS_dataset.csv`, `Fuzzy_dataset.csv`,
`gear_dataset.csv`, `RPM_dataset.csv` and `normal_run_data.txt` (17,558,346 valid CAN messages).

**Sample data:** `data/engineered_train_sample.csv` contains 5,000 rows from the training split: 1,000 randomly
selected messages per class (seed 42), with the 14 engineered features and the class label. It shows the
input format of the models. It is balanced on purpose and does not reflect the real class distribution. All
results in the report were obtained with the full dataset.

## How to run

1. Download the dataset and place the five files (or the downloaded ZIP file) in
   `MyDrive/Car_Hacking_Dataset` on Google Drive.
2. Open `code/CarHacking_Phase2_Final.ipynb` in Google Colab and run all cells.
3. Figures and tables are written to `MyDrive/Car_Hacking_Results`.

The run used Google Colab with a 2-core Intel Xeon CPU and 12.7 GB RAM, and Python 3.13 with
the libraries in `code/requirements.txt` (scikit-learn 1.6.1, NumPy 2.4.6, pandas 2.2.3, Numba 0.64.0,
Matplotlib 3.10.0). All random processes use seed 42.

## Method in brief

- **Parsing:** a DLC-aware parser puts the label of short messages back in the Flag column. Missing bytes are filled with 0 and the DLC is kept.
- **Segmentation and duplicates:** a gap of more than 1 s starts a new recording segment. A normal segment of 891,068 messages that appears in three attack files was kept only once, leaving 14,885,142 messages.
- **Features:** 14 behavioural features describe the message, timing, traffic rates and payload changes within the same CAN ID. Each feature uses only current and past messages. Raw CAN IDs, payload bytes and timestamps are not model inputs.
- **Chronological split:** the first segment of each attack file is split by time into 60% training, 20% validation and 20% test. Later segments and the normal run go to the test split only. This gives 7,868,910 training, 2,533,342 validation and 4,482,890 test messages.
- **Class imbalance:** four strategies were compared (none, class weights, undersampling, oversampling). Class weights were used for the final models.
- **Models and selection:** Logistic Regression (SGD), Decision Tree and Random Forest were tuned on the validation split. The final model was chosen by validation macro F1, and the test split was used only for the final evaluation.

## Main results (test split, 4,482,890 messages)

| Task | Model | Accuracy | Macro F1 | Attack recall | False alarm rate | ROC-AUC |
|---|---|---|---|---|---|---|
| Binary | Logistic Regression | 98.6403% | 96.3018% | 97.1227% | 1.1940% | 0.992894 |
| Binary | **Decision Tree (selected)** | **99.9879%** | **99.9660%** | 99.9662% | **0.0097%** | 0.999881 |
| Binary | Random Forest | 99.9867% | 99.9626% | **99.9898%** | 0.0136% | >0.999999 |
| Multiclass | Logistic Regression | 99.2246% | 97.2211% | 98.6002% | 0.7071% | 0.999588 |
| Multiclass | **Decision Tree (selected)** | **99.9940%** | **99.9724%** | 99.9828% | **0.0047%** | 0.999967 |
| Multiclass | Random Forest | 99.9876% | 99.9395% | **99.9912%** | 0.0127% | >0.999999 |

These results apply to the evaluated conditions: one vehicle, known attack types and offline evaluation.
Generalization to unseen attacks, other vehicles and real-time use was not tested. See Section VIII of the report.

## Group members

| Name | Student Number |
|---|---|
| Khaled Alaqad | 2221251351 |
| Muhammed Enes Sabuncu | 2221251044 |
| Muhammet Usama Yıldırım | 2121251028 |
| Abdulrahman Zeineddin | 2321051355 |
| Ömer Faruk Dere | 2221251002 |
