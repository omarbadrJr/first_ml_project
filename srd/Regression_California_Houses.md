# Software Requirements Document
## Problem Statement 2 — Regression (California House Prices)

---

### 1. Overview

| Field | Details |
|---|---|
| **Course** | Introduction to Machine Learning |
| **Institution** | Alexandria National University — FCDS |
| **Assignment** | Assignment 1 |
| **Problem Type** | Regression |
| **Dataset** | California House Prices (1990 Census) |
| **Due Date** | March 23, 2025 |

---

### 2. Problem Description

The California House Prices dataset contains summary statistics about housing blocks in California, derived from the 1990 census. The goal is to **predict the Median House Value** for each block using regression models. Three variants of linear regression are required: standard Linear Regression, Lasso, and Ridge.

---

### 3. Dataset Description

The dataset is available at:
> https://drive.google.com/drive/folders/1VZM_IzvoZUKWrdUIhEadv4X9kflQW0gA?usp=sharing

#### Features (Inputs)

| Column | Description | Unit |
|---|---|---|
| Median Income | Median household income per block | Tens of thousands USD |
| Median Age | Median age of houses in the block | Years |
| Total Rooms | Total rooms per block | Count |
| Total Bedrooms | Total bedrooms per block | Count |
| Population | Total residents per block | Count |
| Households | Total household units per block | Count |
| Latitude | Geographic latitude | Degrees |
| Longitude | Geographic longitude | Degrees |
| Distance to Coast | Distance to nearest coast point | Meters |
| Distance to Los Angeles | Distance to LA center | Meters |
| Distance to San Diego | Distance to San Diego center | Meters |
| Distance to San Jose | Distance to San Jose center | Meters |
| Distance to San Francisco | Distance to SF center | Meters |

#### Target (Output)

| Column | Description | Unit |
|---|---|---|
| Median House Value | Median house value per block | USD |

---

### 4. Functional Requirements

#### 4.1 Data Loading & Preprocessing

| ID | Requirement |
|---|---|
| FR-01 | Download and load the California House Prices dataset from the provided Google Drive link. |
| FR-02 | Inspect the dataset for missing values and handle them appropriately (e.g., drop or impute). |
| FR-03 | Perform exploratory data analysis (EDA) — distributions, correlations, outliers. |
| FR-04 | Apply feature scaling/normalization if needed (especially important for Lasso and Ridge). |

#### 4.2 Data Splitting

| ID | Requirement |
|---|---|
| FR-05 | Split the dataset randomly into: **70% training**, **15% validation**, **15% testing**. |
| FR-06 | The test set must **not** be used during model parameter tuning (e.g., choosing regularization strength). |
| FR-07 | Splitting must be **random** with a fixed random seed for reproducibility. |

#### 4.3 Model Training

| ID | Requirement |
|---|---|
| FR-08 | Train a **Linear Regression** (Ordinary Least Squares) model on the training set. |
| FR-09 | Train a **Lasso Regression** (L1 regularization) model. Tune the `alpha` hyperparameter using the validation set. |
| FR-10 | Train a **Ridge Regression** (L2 regularization) model. Tune the `alpha` hyperparameter using the validation set. |
| FR-11 | All three models must predict `Median House Value` as the target variable. |

#### 4.4 Evaluation & Reporting

| ID | Requirement |
|---|---|
| FR-12 | Report **Mean Squared Error (MSE)** for all three models on both validation and test sets. |
| FR-13 | Report **Mean Absolute Error (MAE)** for all three models on both validation and test sets. |
| FR-14 | Include written comments comparing the three models in terms of error metrics and behavior. |
| FR-15 | Discuss the effect of regularization (Lasso vs Ridge) on the model's performance and feature coefficients. |

---

### 5. Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-01 | Implementation must be in **Python** using a Jupyter Notebook (`.ipynb`). |
| NFR-02 | Use **NumPy**, **Pandas**, and **Scikit-Learn** as the primary ML frameworks. |
| NFR-03 | Visualizations (e.g., actual vs predicted plots, residual plots) are encouraged using **Matplotlib** or **Seaborn**. |
| NFR-04 | All code cells must be accompanied by **Markdown cells** explaining each step. |
| NFR-05 | The notebook must be exportable to **PDF**. |
| NFR-06 | Results must be **reproducible** via a fixed random seed. |

---

### 6. Inputs & Outputs

#### Inputs
- California House Prices CSV file (from provided Drive link)
- 13 feature columns (see Section 3)
- Target: `Median House Value`

#### Outputs
- Cleaned and split datasets (train / validation / test)
- Three trained regression models (Linear, Lasso, Ridge)
- Metrics table: MSE and MAE per model
- Written analysis comparing models

---

### 7. Constraints

- The test set must remain **unseen** until final evaluation.
- Hyperparameter tuning (e.g., `alpha` for Lasso/Ridge) must be done on the **validation set only**.
- No external datasets or pre-trained models may be used.
- Feature engineering is optional but must be documented if applied.

---

### 8. Deliverables

| File | Description |
|---|---|
| `<id>_assignment.zip` | Zipped archive containing both the `.ipynb` notebook and the exported `.pdf` |

> **Naming rule:** Use any one team member's student ID in the zip filename.

---

### 9. Grading Breakdown (Regression portion — 40%)

| Criteria | Weight |
|---|---|
| Using regression models correctly | 10% |
| Trying all three variants (Linear, Lasso, Ridge) | 10% |
| Reporting MSE & MAE with reasonable comments | 10% |
| Demonstrating understanding of the regression algorithms | 10% |

> Data splitting contributes an additional **20%** shared with Problem 1.

---

### 10. Algorithm Reference

| Model | Regularization | Key Hyperparameter | Behavior |
|---|---|---|---|
| Linear Regression | None (OLS) | — | Minimizes sum of squared residuals |
| Ridge Regression | L2 (squared penalty) | `alpha` | Shrinks all coefficients — none go exactly to zero |
| Lasso Regression | L1 (absolute penalty) | `alpha` | Can force some coefficients to exactly zero (feature selection) |
