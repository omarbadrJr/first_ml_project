# Machine Learning Assignment 1

**Course:** Introduction to Machine Learning  
**Institution:** Alexandria National University — FCDS  
**Semester:** Spring 2025

---

## Overview

This project contains two machine learning problems:

1. **KNN Classification** - Classifying gamma rays vs hadrons using the MAGIC Gamma Telescope dataset
2. **Regression** - Predicting California house prices using Linear, Ridge, and Lasso regression

---

## Project Structure

```
ml/
├── data/
│   ├── raw/                          # Original datasets
│   │   ├── magic04.data              # MAGIC Gamma Telescope dataset
│   │   └── California_Houses.csv     # California House Prices dataset
│   └── processed/                    # Preprocessed data
│       ├── magic gamma/              # Processed KNN data (train/val/test)
│       └── california/               # Processed regression data (train/val/test)
├── src/
│   ├── magic_gamma.ipynb             # KNN Classification notebook
│   └── california_regression.ipynb   # Regression notebook
├── srd/
│   ├── KNN_Classification.md         # Requirements for Problem 1
│   └── Regression_California_Houses.md  # Requirements for Problem 2
└── README.md
```

---

## Problem 1: KNN Classification

### Dataset
- **Name:** MAGIC Gamma Telescope
- **Samples:** 19,020 (imbalanced → balanced to 13,376)
- **Features:** 10 continuous attributes
- **Target:** Binary classification (g = gamma, h = hadron)

### Approach
1. Load and explore data
2. Balance classes using random undersampling
3. Split: 70% train, 15% validation, 15% test
4. Scale features using StandardScaler
5. Train KNN with k = 1, 3, 5, 7, 9, 11, 13, 15, 17, 19, 21
6. Select best k based on validation F1-score
7. Evaluate on test set

### Metrics
- Accuracy, Precision, Recall, F1-Score
- Confusion Matrix

---

## Problem 2: Regression

### Dataset
- **Name:** California House Prices (1990 Census)
- **Samples:** 20,640
- **Features:** 13 attributes (income, location, rooms, etc.)
- **Target:** Median House Value (USD)

### Models
1. **Linear Regression** - No regularization (baseline)
2. **Ridge Regression** - L2 penalty (shrinks coefficients)
3. **Lasso Regression** - L1 penalty (can eliminate features)

### Approach
1. Load and explore data
2. Split: 70% train, 15% validation, 15% test
3. Scale features using StandardScaler
4. Train all three models
5. Tune alpha for Ridge and Lasso on validation set
6. Compare on test set

### Metrics
- Mean Squared Error (MSE)
- Mean Absolute Error (MAE)

---

## Requirements

- Python 3.8+
- NumPy
- Pandas
- Scikit-Learn
- Matplotlib
- Seaborn

### Install Dependencies
```bash
pip install numpy pandas scikit-learn matplotlib seaborn
```

---

## How to Run

1. Open Jupyter Notebook:
   ```bash
   jupyter notebook
   ```

2. Navigate to `src/` folder

3. Run the notebooks:
   - `magic_gamma.ipynb` for KNN Classification
   - `california_regression.ipynb` for Regression

---

## Results Summary

### KNN Classification (Problem 1)
| Metric | Test Score |
|--------|------------|
| Best k | Selected via validation F1 |
| Accuracy | ~83% |
| F1-Score | ~0.83 |

### Regression (Problem 2)
| Model | Test MSE | Test MAE |
|-------|----------|----------|
| Linear | ~4.9B | ~50K |
| Ridge | ~4.9B | ~50K |
| Lasso | ~4.9B | ~50K |

*Note: Actual results may vary slightly based on random seed.*

---

## Authors

Alexandria National University - FCDS Students

---

## License

This project is for educational purposes only.
