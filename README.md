# Docker Container Escape Detection Using Machine Learning

A machine learning approach to detecting **container escape attacks** in cloud environments. The project classifies Docker containers as **safe** or **vulnerable** from their runtime behavior: Linux capabilities, system call sequences and system call return values.

Cloud Computing course project, Department of Computer Engineering, Haliç University.

## Highlights

- Lightweight numerical features engineered from raw capability, system call and return value logs
- Five classifiers evaluated: **Random Forest**, **K-Nearest Neighbors**, **Naive Bayes**, **SVM** and **Logistic Regression**
- **Random Forest** with all feature groups performed best: **99.99% accuracy, ROC-AUC 1.00**
- **Data leakage prevention:** duplicate records removed and the `ContainerName` field excluded, since it reveals the label

## Dataset

Docker Container Escape dataset: 61,297 runtime records from Docker containers with normal and escape-related behavior (48,142 after removing duplicates).

| Field | Description |
| --- | --- |
| `AddedCapabilitiesList` | Linux capabilities added to the container |
| `DroppedCapabilitiesList` | Linux capabilities dropped by the container |
| `SystemCallsList` | Sequence of system calls |
| `ReturnValueList` | System call return values |
| `IsSafe` | Target label (1 = safe, 0 = vulnerable) |

The dataset file is not included in this repository because of its size (about 53 MB).

![Class distribution](results/01_class_distribution.png)

## Methodology

1. **Cleaning:** duplicate records removed; empty list fields filled with empty strings.
2. **Parsing:** list fields tokenized with regular expressions.
3. **Feature engineering**, in three groups:

| Group | Features |
| --- | --- |
| Capability | `AddedCapabilityCount`, `DroppedCapabilityCount`, `NetCapabilityCount`, `TotalCapabilityCount` |
| System call | `SystemCallCount`, `UniqueSystemCallCount`, `SystemCallDiversity` |
| Return value | `ReturnValueCount`, `UniqueReturnValueCount`, `ReturnValueDiversity` |

4. **Split:** stratified 75/25 train-test split with a fixed random state.
5. **Models:** each classical model is trained on one feature group, and Random Forest on all three, to see how much each type of behavior reveals on its own:

| Model | Feature group | Configuration |
| --- | --- | --- |
| Random Forest | All | 50 trees, max depth 6 |
| K-Nearest Neighbors | System call | k = 301, standardized |
| Naive Bayes | Return value | Gaussian |
| SVM | Return value | Polynomial kernel (degree 2), C = 0.1, standardized |
| Logistic Regression | Capability | C = 0.001, standardized |

6. **Evaluation:** accuracy, precision, recall, F1-score, ROC-AUC, ROC curves and confusion matrices.

## Results

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
| --- | --- | --- | --- | --- | --- |
| **Random Forest** | **0.9999** | **0.9999** | **1.0000** | **0.9999** | **1.0000** |
| K-Nearest Neighbors | 0.9532 | 0.9411 | 0.9852 | 0.9626 | 0.9922 |
| Naive Bayes | 0.9199 | 0.9057 | 0.9700 | 0.9368 | 0.9492 |
| SVM | 0.9066 | 0.8801 | 0.9810 | 0.9278 | 0.8920 |
| Logistic Regression | 0.8701 | 0.8248 | 1.0000 | 0.9040 | 0.8328 |

![All metrics comparison](results/04_all_metrics_grouped_bar.png)

![ROC curves](results/03_roc_curve_comparison.png)

![Confusion matrices](results/06_combined_confusion_matrices.png)

Combining all behavior types lets Random Forest capture the interaction between capability changes and runtime activity, which no single feature group achieves alone.

## Limitations

- **Unequal comparison:** the classical models each see only one feature group and use fixed, strongly regularized settings, while Random Forest uses all features. A fairer benchmark would train every model on all features with tuned hyperparameters.
- **Controlled data:** the dataset was generated in a controlled environment where safe and vulnerable behavior separate clearly. Accuracy on real-world container traffic is likely to be lower.

## Getting Started

```bash
git clone https://github.com/ekindenizpolat/docker-escape-detection.git
cd docker-escape-detection
pip install -r requirements.txt

# Place "Docker Container Escape(in).csv" in the project folder, then:
python main.py
```

All charts, the results table and a project summary are written to `results/`.

## Project Structure

```
├── main.py      # preprocessing, feature engineering, training, evaluation and charts
└── results/     # charts (PNG), model_comparison_results.csv, project_summary.txt
```

## Tech Stack

Python · Pandas · NumPy · Scikit-learn · Matplotlib

## Authors

- **Ekin Deniz Polat**
- **İrem İnç**

Department of Computer Engineering, Haliç University, İstanbul
