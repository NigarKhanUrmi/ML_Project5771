# Machine Learning-Based DDoS Attack Detection

## Project Overview

This project investigates the use of machine learning to detect Distributed Denial-of-Service (DDoS) attacks by distinguishing malicious network traffic from benign traffic using the CIC-DDoS2019 dataset.

The primary objective is to evaluate how feature selection affects classification performance and computational efficiency. We compare a baseline Random Forest model with an advanced XGBoost model and investigate whether reducing the number of input features can maintain detection performance while lowering computational cost.

## Dataset

- **Dataset:** CIC-DDoS2019
- **Source:** [CIC-DDoS2019 Dataset – Mendeley Data](https://data.mendeley.com/)
- **Sample size:** 20,000 records
- **Benign records:** 10,000
- **DDoS records:** 10,000
- **Original numerical features:** 66
- **Selected features:** 22 using Pearson correlation

The dataset contains network-flow characteristics such as flow duration, packet counts, packet lengths, and traffic rates.

## Models and Methodology

The project follows these main steps:

1. **Data Preprocessing:** Handling missing values, infinite values, duplicate records, and irrelevant columns.
2. **Exploratory Data Analysis:** Analyzing feature distributions, correlations, outliers, and network traffic patterns.
3. **Clustering:** Applying K-Means and PCA to explore natural groupings in network traffic.
4. **Feature Selection:** Selecting 22 features using Pearson correlation and comparing them with all 66 features.
5. **Baseline Model:** Evaluating Random Forest for DDoS classification.
6. **Advanced Model:** Training and optimizing XGBoost using RandomizedSearchCV.
7. **Threshold Analysis:** Investigating classification thresholds to reduce false negatives.
8. **Evaluation:** Comparing classification performance and computational efficiency.

## Evaluation Metrics

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix
- Training Time
- Prediction Time

## Repository Structure

```text
DDoS-Detection/
│
├── notebook/
│   └── DDoS_Attack_Detection_ML.ipynb
│
├── data/
│   └── CIC-DDoS2019_balanced_20K.xlsx
│
└── README.md
```

*Note: Update the filenames above to match the actual names in your repository.*

## How to Run

1. Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Navigate to the project directory:

```bash
cd DDoS-Detection
```

3. Install the required libraries:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn xgboost tensorflow openpyxl jupyter
```

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open the project notebook and execute the cells in order.

Make sure the dataset file is located in the expected data directory before running the notebook.

## Key Research Findings

The experiments show that:

- Random Forest provides a strong baseline for DDoS classification.
- XGBoost achieves consistently high classification performance.
- Pearson feature selection reduces the input dimensionality from 66 to 22 features while maintaining competitive performance.
- Hyperparameter tuning improves the performance of the 66-feature XGBoost model.
- Decision-threshold analysis highlights the trade-off between detecting more attacks and increasing false positives.

## Limitations

The experiments use a balanced sample of 20,000 records from a historical benchmark dataset. Therefore, the results may not fully represent real-world network traffic or previously unseen attack patterns.

## Reference

Becerra-Suarez, F. L., Fernández-Roman, I., & Forero, M. G. (2024). *Improvement of Distributed Denial of Service Attack Detection through Machine Learning and Data Processing*. Mathematics, 12(9), 1294.

https://doi.org/10.3390/math12091294

## Authors

- Nigar Sultana
- William Amponsah

**Project:** Python for Machine Learning
