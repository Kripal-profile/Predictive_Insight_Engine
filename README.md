# Predictive Insight Engine

**House Price Prediction using Regression Techniques**

**Author:** Kripal Prajapati

A machine-learning project that predicts house prices (INR) from property features. It covers data exploration, simple / multiple / polynomial linear regression, gradient descent implemented from scratch, and bias–variance diagnostics.

---

## Project Files

| File | Description |
|------|-------------|
| `predictive_insight_Engine.ipynb` | Jupyter notebook with all tasks (Parts B–H) |
| `RealEstate_HousePrice_Dataset_4200.xlsx` | Dataset (4,200 houses, 12 columns) |
| `Project_1_Theory.docx` | Theory answers (Parts A, E, F, G, H, I) |
| `Predictive_Insight_Engine_Report.docx` | Full project report |
| `images/` | Figures used in the report |

## Dataset

- **Rows:** 4,200 | **Columns:** 12 | No missing values, no duplicates
- **Target (y):** `house_price_inr`
- **Features (X):** `area_sqft`, `bedrooms`, `bathrooms`, `location_score`, `age_years`, `distance_city_km`, `lot_size_sqft`, `has_garage`, `has_pool`, `renovation_years_ago`
- `house_id` is an identifier and is dropped.

## What Is Covered

| Part | Topic |
|------|-------|
| A | Conceptual understanding (supervised learning, regression vs classification, assumptions, bias–variance) |
| B | Dataset understanding, visualisation, correlation, train/test split |
| C | Simple Linear Regression, slope/intercept, assumption checks |
| D | Evaluation metrics (MSE, MAE, RMSE, R², Adjusted R²) |
| E | Multiple Linear Regression and comparison |
| F | Polynomial Regression (degree 2 and 3) |
| G | Batch, Stochastic and Mini-Batch Gradient Descent |
| H | Bias–variance analysis |
| I | Final analysis and business interpretation |

## Results

| Model | MAE (INR) | RMSE (INR) | R² |
|-------|-----------|------------|----|
| Simple Linear Regression (area) | 6,298,485 | 8,158,633 | 0.566 |
| Polynomial Regression (degree 2) | 6,292,395 | 8,183,089 | 0.563 |
| Polynomial Regression (degree 3) | 6,312,055 | 8,206,373 | 0.560 |
| **Multiple Linear Regression** | **2,604,991** | **3,548,650** | **0.918** |

**Gradient descent (area → price, standardised data)**

| Method | Final loss | Training time |
|--------|-----------|---------------|
| Batch | 0.4277 | 0.003 s |
| Stochastic | 0.4342 | 2.207 s |
| Mini-batch (32) | 0.4277 | 0.148 s |

### Key Findings

- **Multiple Linear Regression is the best model** (R² = 0.918) and generalises well (train and test errors are close).
- `location_score` is the strongest driver of price; `area_sqft` is the strongest single feature (correlation 0.755).
- Polynomial terms on area alone do not help, so the relationship is essentially linear and the single-feature models underfit.
- Mini-batch gradient descent gives the best balance of speed and stability.

## Technologies

Python, NumPy, pandas, Matplotlib, Seaborn, SciPy, scikit-learn, Jupyter Notebook

## How to Run

```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn openpyxl jupyter
jupyter notebook predictive_insight_Engine.ipynb
```

Keep the Excel dataset in the same folder as the notebook. Note that the notebook reads the file as `RealEstate_HousePrice_Dataset_4200 (1).xlsx`, so rename the dataset or update the path in the first code cell.

## Author

**Kripal Prajapati**
