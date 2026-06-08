# 🏠 House Price Prediction - AI/ML Internship Task 6

## 📌 Task Objective
To build a machine learning model that predicts house prices based on features like size, number of bedrooms, bathrooms, condition, and grade. The goal was to compare different regression models and evaluate performance using standard metrics.

## 📊 Dataset Used
- **Name:** King County House Sales Dataset
- **Source:** Kaggle
- **Shape:** 4600 rows × 18 columns
- **Key Features Used:** `sqft_living`, `bedrooms`, `bathrooms`, `floors`, `condition`, `grade`, `yr_built`
- **Dropped Features:** `date`, `street`, `city`, `statezip`, `country` (non-numeric/irrelevant)

## 🤖 Models Applied
1. **Linear Regression** - Baseline model
   - Applied log transformation + StandardScaler due to non-linear data
2. **Random Forest Regressor** - Ensemble model for better performance
   - `n_estimators=100`, `random_state=42`

## 📈 Key Results and Findings

| Metric | Linear Regression | Random Forest | Improvement |
| --- | --- | --- | --- |
| **R² Score** | 0.032 | 0.407 | 13x Better |
| **RMSE** | $246,376 | $188,465 | 23.5% Lower |
| **MAE** | - | $133,591 | - |

### 🔍 Key Findings:
1. **Random Forest performed 13x better** than Linear Regression, proving house prices have non-linear relationships.
2. **Most Important Feature:** `sqft_living` with 46% importance. House size is the biggest price driver.
3. **Model Limitation:** R² of 0.407 indicates location data is critical. Real estate prices depend 60%+ on location, which was not in this dataset.
4. **Prediction Example:** A 2500 sqft, 3 bed, 2 bath house with grade 7 and condition 3 is predicted at **$781,275**.



## 📝 Conclusion
This project demonstrates the importance of choosing the right model for the data. Linear models fail on complex real estate data, while ensemble methods like Random Forest capture non-linear patterns effectively. For production use, adding location, school ratings, and crime data would significantly improve accuracy.
