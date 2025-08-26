# Tourism Product Prediction Project

## Overview

This project analyzes customer data from a tourism company to predict whether a customer will purchase a product, using multiple machine learning algorithms. Key steps include data cleaning, exploratory data analysis, feature engineering, model training/evaluation, and actionable business insights.

## Contents

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Missing Value Handling
- Feature Engineering
- Model Comparison
- Business Recommendations

## Dataset

The dataset contains customer interaction and demographic details. Key columns:
- Age, MonthlyIncome, NumberOfTrips, Gender, MaritalStatus
- CustomerID, TypeofContact, DurationOfPitch, PitchSatisfactionScore, etc.

Missing values were handled using median (for numerics) and mode (for categoricals). Outliers were treated where relevant.

## Approach

1. **Data Cleaning**  
   Removed or imputed missing values, handled unexpected categories, converted datatypes.

2. **Exploratory Data Analysis**  
   Produced summary statistics, distribution plots, and outlier detection.

3. **Feature Engineering**  
   Dropped identifier columns, created dummies for categorical variables.

4. **Model Building**  
   Trained and evaluated:
   - Decision Tree (with pruning/tuning)
   - Random Forest
   - Bagging
   - AdaBoost
   - Gradient Boosting
   - Stacking
   - XGBoost

5. **Model Evaluation**  
   Compared accuracy, precision, recall, and F1-scores across all models. Stacking and XGBoost delivered the top results for correctly classifying buyers and non-buyers.

6. **Business Insights**  
   Actionable recommendations for targeting the most promising customers, improving product pitches, and optimizing marketing strategy.

## Results

- Stacking and XGBoost models achieved the best predictive performance.
- Key predictors of purchase include MonthlyIncome, NumberOfTrips, CityTier, and PitchSatisfactionScore.
- Buyer detection (recall/F1) is significantly better with ensemble models.

## Getting Started

1. Clone this repository:

2. Install dependencies:

3. Run the main notebook (`.ipynb`) or Python script to reproduce results.

## Usage

- Modify `Tourism.xlsx` with a new dataset, and rerun the notebook to get updated predictions and insights.
- Extend the analysis or models for further optimization.

## License

This project is licensed under the MIT License.

## Contact

For questions or collaboration, reach out via [your- SiddharthRai2987(mailto:siddharthrai2987@gmail.com).

