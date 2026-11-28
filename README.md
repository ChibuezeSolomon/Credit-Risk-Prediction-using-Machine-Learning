# Credit Risk Prediction Using Machine Learning

## Project Overview

This project develops a machine learning classification system to predict customer credit risk by identifying borrowers who are more likely to default on their loans.

The objective is to support financial institutions in making more informed lending decisions, identifying potentially high-risk borrowers, and managing credit-related financial losses.

Multiple machine learning algorithms were implemented, evaluated, and compared using business-relevant performance metrics, including Precision, Recall, F1-score, and ROC-AUC.

Special attention was given to class imbalance and the importance of detecting high-risk customers.

## Project Objectives

- Predict customer credit risk (Good vs. Bad).
- Handle imbalanced classification data.
- Improve the detection of high-risk borrowers.
- Compare multiple machine learning algorithms.
- Evaluate models using classification and ranking metrics.
- Select a model based on predictive performance and business considerations.

## Dataset

The dataset contains customer financial and demographic information, including:

- Age
- Job
- Housing status
- Credit amount
- Loan duration
- Account information
- Loan purpose

**Key Challenge:** The dataset contains fewer high-risk customers than low-risk customers, making accurate detection of risky borrowers more challenging.

Misclassifying a high-risk borrower as low-risk can expose a financial institution to potential loan losses.

## Project Workflow

### 1. Data Preprocessing

- Handled missing values.
- Performed feature engineering, including credit ratios and financial burden metrics.
- Applied percentile-based capping to handle extreme values.
- Encoded categorical variables.

### 2. Feature Selection

- Conducted correlation analysis.
- Identified and removed redundant features.
- Selected relevant variables for model development.

### 3. Data Transformation

- Scaled numerical features using StandardScaler.
- Applied log transformations to address skewness where appropriate.

### 4. Handling Class Imbalance

SMOTE (Synthetic Minority Over-sampling Technique) was applied to the training data to address class imbalance and improve the model's ability to identify high-risk borrowers.

### 5. Model Development

Five classification algorithms were implemented and evaluated:

- Logistic Regression
- Support Vector Machine (SVM)
- Random Forest
- K-Nearest Neighbors (KNN)
- XGBoost

### 6. Model Optimization

- Applied GridSearchCV for hyperparameter tuning.
- Evaluated classification performance using multiple metrics.
- Adjusted the classification threshold to 0.35 to prioritize the detection of high-risk borrowers.

## Model Performance Evaluation

The models were evaluated using the following metrics:

- **Accuracy:** Overall proportion of correct predictions.
- **Precision:** Proportion of predicted high-risk customers who were actually high-risk.
- **Recall:** Proportion of actual high-risk customers correctly identified.
- **F1-score:** Balance between precision and recall.
- **ROC-AUC:** Ability of the model to distinguish between high-risk and low-risk customers across classification thresholds.

### Model Comparison

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.625 | 0.434 | 0.817 | 0.566 | 0.786 |
| SVM | 0.715 | 0.516 | 0.783 | 0.623 | 0.751 |
| Random Forest | 0.640 | 0.445 | 0.817 | 0.576 | 0.765 |
| KNN | 0.665 | 0.466 | 0.800 | 0.589 | 0.762 |
| XGBoost | 0.665 | 0.466 | 0.800 | 0.589 | 0.762 |

## Key Findings

### Logistic Regression Achieved the Highest ROC-AUC

Logistic Regression recorded the highest ROC-AUC of 0.786, indicating the strongest overall class discrimination among the evaluated models based on this metric.

### High Recall for Risky Borrowers

Logistic Regression and Random Forest both achieved a recall of 0.817 for the high-risk class.

This means they correctly identified approximately 81.7% of actual high-risk customers in the evaluated dataset.

### Precision and Recall Trade-off

The relatively lower precision indicates that some customers predicted as high-risk were actually low-risk.

This reflects the project's emphasis on identifying more potentially risky borrowers, even if this results in additional false-positive predictions.

### Importance of Threshold Tuning

The classification threshold was adjusted to 0.35 to improve the model's focus on detecting high-risk borrowers.

Threshold selection is important in credit risk modelling because financial institutions must balance missed defaults against unnecessary rejection of creditworthy applicants.

## Final Model Selection

**Selected Model: Logistic Regression**

Logistic Regression was selected based on:

- Highest ROC-AUC among the evaluated models (0.786).
- Strong recall for high-risk customers (0.817).
- Interpretability, which is valuable in financial decision-making.
- A useful balance between risk detection and model transparency.

Although SVM achieved higher accuracy and F1-score, Logistic Regression offered stronger ROC-AUC and equal recall to Random Forest.

The final selection reflects the project's emphasis on detecting potentially risky borrowers and maintaining model interpretability.

## Visualisations

The project includes:

- Model performance comparison charts.
- ROC-AUC comparison.
- Recall comparison across models.

These visualisations support the evaluation and comparison of the different classification approaches.

## Business Relevance

A credit risk prediction system can help financial institutions:

- Identify potentially high-risk borrowers.
- Support more informed credit approval decisions.
- Reduce exposure to potential loan defaults.
- Balance lending opportunities against credit risk.
- Improve transparency through interpretable model predictions.

**Note:** This project is an analytical prototype. Production lending decisions would require additional validation, probability calibration, fairness assessment, regulatory review, and monitoring.

## Future Improvements

- Advanced hyperparameter optimization.
- Cost-sensitive learning.
- Probability calibration.
- Explainable AI techniques.
- Model deployment through a web application or API.
- Ongoing model performance monitoring.

## Conclusion

This project demonstrates how machine learning can support credit risk assessment by identifying borrowers who may be more likely to default.

Among the five evaluated algorithms, Logistic Regression achieved the highest ROC-AUC of 0.786 and a recall of 0.817 for the high-risk class.

The results highlight the importance of handling class imbalance, selecting appropriate evaluation metrics, and adjusting classification thresholds according to business priorities.

## Technology Stack

- **Programming:** Python
- **Data Manipulation:** Pandas, NumPy
- **Machine Learning:** Scikit-learn, XGBoost
- **Data Visualisation:** Matplotlib
- **Model Optimization:** GridSearchCV
- **Imbalance Handling:** SMOTE

## Author

**Chibueze S. Imediegwu**

Data Scientist | Machine Learning Engineer

## Contact

For questions, collaboration, or feedback, feel free to connect with me.
