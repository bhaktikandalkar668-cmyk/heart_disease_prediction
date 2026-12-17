# Heart Disease Prediction Using Machine Learning

A machine learning project that predicts the presence or absence of heart disease based on patient health-related attributes using a Random Forest classifier.

**Project Type:** Binary Classification  
**Language:** Python  
**Final Model:** Random Forest Classifier

## 1. Project Overview

This project demonstrates an end-to-end machine learning workflow, from data preprocessing and exploratory data analysis (EDA) to model training, evaluation and prediction.

Multiple classification algorithms were compared, and hyperparameter tuning was performed using RandomizedSearchCV to select the final model.

## 2. Dataset

The dataset contains **918 records, 11 input features and 1 target variable**.

Key features include:

- Age and Sex
- ChestPainType
- RestingBP and Cholesterol
- FastingBS and RestingECG
- MaxHR and ExerciseAngina
- Oldpeak and ST_Slope

**Target variable — HeartDisease:**
- `0` – No heart disease
- `1` – Heart disease

Data cleaning included handling invalid zero values in RestingBP and Cholesterol as missing values.

## 3. Technologies Used

- Python
- NumPy and Pandas
- Matplotlib and Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## 4. Machine Learning Workflow

1. Data loading, inspection and cleaning.
2. Exploratory Data Analysis using statistical summaries and visualizations.
3. Preprocessing numerical and categorical features using imputation, StandardScaler and OneHotEncoder.
4. Train-test split (80:20) with stratification.
5. Training and comparison of six classification algorithms:
   - Logistic Regression
   - K-Nearest Neighbors (KNN)
   - Decision Tree
   - Random Forest
   - Support Vector Machine (SVM)
   - Gradient Boosting
6. Hyperparameter tuning using RandomizedSearchCV with 5-fold Stratified Cross-Validation.
7. Final model selection, evaluation and prediction.

## 5. Final Model and Evaluation

**Selected Model: Random Forest Classifier**

The Random Forest classifier was selected based on achieving the highest ROC-AUC during 5-fold Stratified Cross-Validation among the tuned models.

Key hyperparameters:

| Parameter                   | Value |
| n_estimators                | 291 |
| max_depth                   | 5 |
| min_samples_split           | 3 |
| min_samples_leaf            | 6 |
| max_features                | log2 |

### Test Performance

| Metric                      | Score |
| Accuracy                    | 86.96% |
| Precision (Heart Disease)   | 86.11% |
| Recall (Heart Disease)      | 91.18% |
| F1-score (Heart Disease)    | 88.57% |
| ROC-AUC                     | 92.62% |

### Confusion Matrix

| Actual / Predicted      | No Disease       | Heart Disease |
| No Disease              | 67               | 15 |
| Heart Disease           | 9                | 93 |

The model correctly identified 93 out of 102 actual heart disease records in the test set.

### Feature Importance

The most influential encoded features included ST_Slope_Up, ST_Slope_Flat, ChestPainType_ASY, ExerciseAngina_Y and Oldpeak.

Feature importance reflects the model's predictive behavior, not medical causation.

## 6. Prediction

The complete preprocessing and classification pipeline was saved using Joblib as:

`models/heart_disease_random_forest.pkl`

A reusable prediction function was developed to accept new input data and return:
- Predicted class.
- Model-estimated probabilities for both classes.

The function was successfully tested with two fictional sample records.

## 7. Project Structure

heart_disease_pred/
│
├── models/
│   └── heart_disease_random_forest.pkl
│
├── heart.csv
├── heart_disease_pred.ipynb
├── README.md
└── requirements.txt

## 8. Github link


## 9. Future Improvements

- Develop an interactive prediction interface using Streamlit.
- Improve validation using independent external datasets.
- Explore probability calibration and threshold optimization.
- Enhance model interpretability.

## 10. Disclaimer

This project is developed for educational purposes only. It has not been clinically validated and must not be used for medical diagnosis, treatment or real-world medical decision-making.

## 11. Conclusion

This project provided practical experience in data preprocessing, exploratory analysis, classification algorithms, hyperparameter tuning, model evaluation and deployment-ready prediction pipelines using Python and Scikit-learn.