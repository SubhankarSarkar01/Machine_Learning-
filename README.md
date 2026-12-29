# Heart Disease Prediction App

An interactive Machine Learning web application that estimates the likelihood of heart disease based on user-provided clinical and demographic features.

> **Disclaimer:** This application is built for educational and demonstration purposes only. It does not provide medical diagnoses or replace professional healthcare evaluation.

## Features

- **Interactive Input Controls:** Adjust patient attributes using sliders, dropdowns, and numeric inputs:
  - Age
  - Sex
  - Chest Pain Type (e.g., `ATA`)
  - Resting Blood Pressure (mm Hg)
  - Serum Cholesterol (mg/dL)
  - Fasting Blood Sugar (> 120 mg/dL)
  - Resting Electrocardiographic Results (e.g., `Normal`)
  - Maximum Heart Rate Achieved
  - Exercise-Induced Angina
  - Oldpeak (ST depression induced by exercise relative to rest)
  - ST Slope (e.g., `Up`)
- **Instant Risk Prediction:** Displays clear status feedback indicating either low risk or high risk of heart disease.

## Repository Structure

> Update the paths below to match the exact files in `SubhankarSarkar01/Machine_Learning-`.

```text
Machine_Learning-/
├── app.py                  # Streamlit application entry point
├── model/                  # Saved ML model / preprocessing pipeline (e.g., .pkl / .joblib)
├── notebooks/              # EDA, feature engineering, and training notebooks
├── requirements.txt        # Python dependencies
└── README.md
```

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/SubhankarSarkar01/Machine_Learning-.git
   cd Machine_Learning-
   ```

2. **Create and activate a virtual environment (recommended)**
   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # macOS / Linux
   source .venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the Streamlit app**
   ```bash
   streamlit run app.py
   ```

## Model & Evaluation Notes

- Add the dataset source (e.g., Heart Failure Prediction dataset) and train/test split details.
- Document the algorithms compared (e.g., Logistic Regression, Random Forest, XGBoost, SVM) and key metrics (Accuracy, Precision, Recall, ROC-AUC).

## Author

- **Subhankar Sarkar** — [GitHub](https://github.com/SubhankarSarkar01/Machine_Learning-)
