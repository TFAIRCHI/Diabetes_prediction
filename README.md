
# Diabetes Prediction with Logistic Regression

## Project Overview
This project builds and evaluates a **Logistic Regression** model using **scikit-learn** to predict whether an individual has been diagnosed with diabetes based on demographic, lifestyle, and health-related features. The workflow includes exploratory data analysis (EDA), feature preprocessing, model training using a pipeline, evaluation with standard classification metrics, and generation of predictions for a held-out test dataset.

The implementation follows best practices for machine learning pipelines, including proper handling of numeric and categorical variables, prevention of data leakage, and reproducible train/test splitting.

---

## Data Source
The dataset used for this project comes from a public Kaggle competition:

**Kaggle Playground Series – Season 5, Episode 12**  
https://www.kaggle.com/competitions/playground-series-s5e12/data?select=train.csv

The data is fully anonymized and publicly available for educational and research use. It contains a mix of numerical and categorical variables related to health indicators and lifestyle factors, along with a binary target variable indicating whether an individual has been diagnosed with diabetes.

---

## Project Structure
```
├── train.csv              # Training dataset (features + target)
├── test.csv               # Test dataset (features only)
├── Final_Results.csv      # Model predictions on test data
├── predict_diabetes.py    # Main Python script / notebook logic
├── README.md              # Project documentation
```

---

## Methodology

### 1. Exploratory Data Analysis (EDA)
- Distribution analysis of numerical features (e.g., age, BMI, blood pressure, cholesterol)
- Frequency analysis of categorical variables (e.g., gender, smoking status, income level)
- Visualization using Matplotlib and Seaborn to identify skewness, outliers, and class imbalance

### 2. Feature Engineering & Preprocessing
- **Numerical features** scaled using `StandardScaler`
- **Categorical features** encoded using `OneHotEncoder` with `handle_unknown='ignore'`
- Binary health indicators treated as categorical where appropriate
- All preprocessing steps combined using a `ColumnTransformer`

### 3. Model Training
- Logistic Regression classifier
- Implemented inside a **scikit-learn Pipeline** to ensure consistent preprocessing
- Train/test split performed prior to model fitting

### 4. Model Evaluation
- Confusion matrix
- Precision, recall, and F1-score
- Overall accuracy

### 5. Prediction Generation
- The trained pipeline is applied directly to the `test.csv` dataset
- Predictions are exported to `Final_Results.csv`

---

## Results & Key Findings

The logistic regression model demonstrated strong performance in identifying individuals diagnosed with diabetes, particularly in terms of **recall for the positive class**, which is critical in medical screening contexts.

**Key results from the test set:**
- **Overall Accuracy:** ~66%
- **Recall (Diabetes = 1):** ~86%
- **Precision (Diabetes = 1):** ~68%
- **F1-Score (Diabetes = 1):** ~0.76

These results indicate that the model is effective at identifying individuals who have diabetes, minimizing false negatives. While some false positives are present, this trade-off is acceptable in a healthcare-oriented prediction task where early identification is prioritized over strict precision.

From a business and analytical perspective, the model highlights the importance of lifestyle and cardiovascular-related features in diabetes prediction and demonstrates how even a relatively simple, interpretable model can provide meaningful predictive power when combined with proper preprocessing and feature handling.

---

## Tools & Libraries
- Python 3.x
- pandas
- NumPy
- scikit-learn
- Matplotlib
- Seaborn

---

## How to Run
1. Download the dataset from Kaggle using the link above
2. Place `train.csv` and `test.csv` in the project directory
3. Run the Python script or notebook containing the modeling pipeline
4. Review evaluation metrics printed to the console
5. Open `Final_Results.csv` for test set predictions

---

## Notes
- This project is intended for **educational and analytical purposes only**
- The model is **not a clinical diagnostic tool**
- Potential enhancements include probability calibration, threshold tuning, and explainability methods such as SHAP

---

## Author
Tyler Fairchild  
MS Data Analytics – Western Governors University
