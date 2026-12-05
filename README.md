# bengaluru-house-price-regression

Data preprocessing and two regression models for Bengaluru house prices: simple linear regression on total area, and multiple linear regression on several features.

## Overview

This project cleans a real-world Bengaluru housing dataset in Python and then predicts price (in lakhs) with two models. Each preprocessing step is applied only where the data needed it, and each is justified in the notebooks and the report.

## Dataset

- **Source:** Kaggle, "Bangalore House Price Data" by Aryan Felix (CC0 licence)
- **Link:** https://www.kaggle.com/datasets/aryanfelix/bangalore-housing-prices
- **File:** `BHP.csv`
- **Size:** 13,320 rows and 9 columns (area type, availability, location, size, society, total sqft, bath, balcony, price)
- **Target:** `price`, in lakhs (1 lakh = 100,000 INR)

The dataset page gives no collection method and has not been updated in about five years, so the listings are a past snapshot of the market.

## Preprocessing

- Cleaned inconsistent labels: `size` converted to `bhk`, spacing fixed in `area_type`, `availability` split into `is_ready` and `months_to_possession`
- Handled missing values: mode for `location`, "Unknown" for `society`, mean for `balcony`, median for `bath` and `bhk`
- Removed duplicate listings
- Converted `total_sqft` to numbers (ranges replaced by their midpoint) and removed impossible values under 100 sqft
- Split the data into 80% training and 20% testing

## Results

**Simple linear regression**
- Predictor: `total_sqft`
- Test R²: 0.35
- MAE: 50.9 lakhs
- RMSE: 123.7 lakhs

**Multiple linear regression**
- Predictors: area, bathrooms, balconies, BHK, area type, possession timing, location and society frequency
- Test R²: 0.42
- MAE: 44.7 lakhs
- RMSE: 117.1 lakhs

- In the simple model, each extra square foot is associated with about Rs 6,650 more in predicted price (p < 0.001).
- In the multiple model, total area and bathrooms have the strongest positive effects. All VIF values are below 10, so multicollinearity is not severe.
- Training and test scores are close in both models, so neither overfits.
- Errors grow with price. The residual plots show non-constant variance, so both models fit expensive homes poorly.

### Screenshots

**Price vs total area with the fitted line (simple model)**

![Price vs total sqft with SLR line](images/slr_scatter.png)

**Residual plot (multiple model)**

![Residual plot](images/mlr_residuals.png)

## Report

The full write-up (domain, data quality issues, preprocessing justification, before and after results, and regression analysis) is in the Word report in this repository.

## Repository Structure

```
.
├── BLR_House_Price_Prediction_SLR.ipynb
├── BLR_House_Price_Prediction_MLR.ipynb
├── BHP.csv
├── Bengaluru_House_Price_Report.docx
├── images/
│   ├── slr_scatter.png
│   └── mlr_residuals.png
└── README.md
```

## How to Run

1. Clone the repository:
   ```
   git clone <your-repo-url>
   cd bengaluru-house-price-regression
   ```
2. Install the libraries:
   ```
   pip install pandas numpy matplotlib seaborn scikit-learn statsmodels jupyter
   ```
3. Open either notebook in Jupyter and run all cells. Keep `BHP.csv` in the same folder as the notebooks.

## Libraries

pandas, numpy, matplotlib, seaborn, scikit-learn, statsmodels

## Limitations

- The target is right-skewed, and a linear model fits the expensive tail poorly.
- Very large `total_sqft` values are probably plot areas, which the models cannot tell apart from built-up areas.
- Location is represented only by frequency in the multiple model, which is a weak proxy for property value.
- Features such as condition and floor are not in the dataset.

## Author

**Rajib Malakar**

- GitHub: https://github.com/rajibmalakar198-design/bengaluru-house-price-regression
- LinkedIn: www.linkedin.com/in/rajib-malakar-56b701448
- Email: rajibmalakar198@gmail.com

