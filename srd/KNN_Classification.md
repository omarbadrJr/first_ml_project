# Software Requirements Document
## Problem Statement 1 — KNN Classification (MAGIC Gamma Telescope)

---

### 1. Overview

| Field | Details |
|---|---|
| **Course** | Introduction to Machine Learning |
| **Institution** | Alexandria National University — FCDS |
| **Assignment** | Assignment 1 |
| **Problem Type** | Binary Classification |
| **Dataset** | MAGIC Gamma Telescope |
| **Due Date** | March 23, 2025 |

---

### 2. Problem Description

The MAGIC Gamma Telescope dataset simulates the registration of high-energy gamma particles in a ground-based atmospheric Cherenkov gamma telescope. The task is to classify telescope events into one of two classes:

- **g** — Gamma (signal)
- **h** — Hadron (background)

The dataset is **class-imbalanced**:
- Gamma events: **12,332**
- Hadron events: **6,688**

---

### 3. Functional Requirements

#### 3.1 Data Preprocessing

| ID | Requirement |
|---|---|
| FR-01 | Load the MAGIC Gamma Telescope dataset. |
| FR-02 | Detect and confirm class imbalance between the `g` and `h` classes. |
| FR-03 | Randomly undersample the majority class (`g`) so both classes are equal in size (6,688 samples each → total: 13,376). |
| FR-04 | Shuffle the balanced dataset before splitting. |

#### 3.2 Data Splitting

| ID | Requirement |
|---|---|
| FR-05 | Split the balanced dataset into three subsets: **70% training**, **15% validation**, **15% testing**. |
| FR-06 | The test set must **not** be used during model parameter tuning. |
| FR-07 | Splitting must be **random** with a fixed random seed for reproducibility. |

#### 3.3 Model Training

| ID | Requirement |
|---|---|
| FR-08 | Apply the **K-Nearest Neighbors (KNN)** classifier to the training data. |
| FR-09 | Train multiple KNN models using different values of `k` (e.g., k = 1, 3, 5, 7, 9, 11, ...). |
| FR-10 | Use the **validation set** to evaluate each `k` value and select the best-performing one. |
| FR-11 | The final selected model must be evaluated **once** on the test set. |

#### 3.4 Evaluation & Reporting

| ID | Requirement |
|---|---|
| FR-12 | Report the following metrics for each trained model (per `k` value): Accuracy, Precision, Recall, F1-Score. |
| FR-13 | Report the **Confusion Matrix** for each model. |
| FR-14 | Include written comments comparing the performance across different `k` values. |
| FR-15 | Identify and justify the best `k` value based on validation results. |

---

### 4. Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-01 | Implementation must be in **Python** using a Jupyter Notebook (`.ipynb`). |
| NFR-02 | Use **NumPy**, **Pandas**, and **Scikit-Learn** as the primary ML frameworks. |
| NFR-03 | All code must be accompanied by **Markdown cells** with explanations. |
| NFR-04 | The notebook must be exportable to **PDF**. |
| NFR-05 | Results must be **reproducible** via a fixed random seed. |

---

### 5. Inputs & Outputs

#### Inputs
- MAGIC Gamma Telescope dataset (CSV or UCI repository format)
- Features: 10 continuous attributes (fLength, fWidth, fSize, fConc, fConc1, fAsym, fM3Long, fM3Trans, fAlpha, fDist)
- Target label: `class` — `g` (gamma) or `h` (hadron)

#### Outputs
- Balanced and split datasets (train / validation / test)
- Trained KNN models for each tested `k`
- Per-model metrics table (Accuracy, Precision, Recall, F1-Score)
- Confusion matrices
- Best `k` value with justification comments

---

### 6. Constraints

- The test set must remain **unseen** until final evaluation.
- Only **random undersampling** of the gamma class is permitted for balancing (no oversampling or SMOTE).
- No external datasets or pre-trained models may be used.

---

### 7. Deliverables

| File | Description |
|---|---|
| `<id>_assignment.zip` | Zipped archive containing both the `.ipynb` notebook and the exported `.pdf` |

> **Naming rule:** Use any one team member's student ID in the zip filename.

---

### 8. Grading Breakdown (Classification portion — 40%)

| Criteria | Weight |
|---|---|
| Using the KNN model correctly | 10% |
| Trying different `k` values | 10% |
| Reporting all required metrics with reasonable comments | 10% |
| Demonstrating understanding of the KNN algorithm | 10% |

> Data splitting contributes an additional **20%** shared with Problem 2.
