# Intelligent Customer Churn Prediction & Business Decision Support System

## Project Overview

This project uses Machine Learning to predict customer churn and identify customers who are likely to discontinue a service.

The objective is to help businesses understand customer behaviour, identify potential churn risks, and make data-driven decisions to improve customer retention.

The project follows an end-to-end Machine Learning workflow, from data cleaning and exploratory data analysis to model development, evaluation, and interactive predictions using Jupyter Notebook.

## Objectives

- Analyze customer data to understand churn patterns.
- Perform data cleaning and preprocessing.
- Identify important factors associated with customer churn.
- Build and compare multiple Machine Learning classification models.
- Evaluate model performance using appropriate metrics.
- Create an interactive customer churn prediction demonstration in Jupyter Notebook.
- Provide business insights and customer retention recommendations.

## Dataset

**Dataset:** IBM Telco Customer Churn Dataset

**Source:** [IBM Telco Customer Churn Dataset](https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv)

- Total Records: 7,043
- Total Features: 21
- Target Variable: `Churn`
- Prediction Classes: Yes (Churn) and No (No Churn)

The dataset contains customer information such as demographics, tenure, contract type, payment method, internet services, and monthly charges.

*Note: Refer to the original dataset source for applicable usage and licensing terms.*

## Technologies Used

- **Python** – Programming language
- **Jupyter Notebook** – Development and analysis environment
- **Pandas & NumPy** – Data manipulation and preprocessing
- **Matplotlib & Seaborn** – Data visualization
- **Scikit-learn** – Machine Learning and model evaluation
- **Joblib** – Model saving and loading
- **IPyWidgets** – Interactive prediction interface inside Jupyter Notebook

## Project Workflow

### 1. Data Collection and Understanding
- Loaded the Telco Customer Churn dataset.
- Inspected dataset dimensions, data types, and statistical summaries.
- Analyzed the distribution of the target variable.

### 2. Data Cleaning and Preprocessing
- Handled missing values.
- Removed duplicate records.
- Converted `TotalCharges` into numeric format.
- Handled inconsistent values and unnecessary columns.
- Removed irrelevant customer identifiers.
- Prepared numerical and categorical features.

### 3. Exploratory Data Analysis (EDA)

Analyzed customer churn patterns using visualizations and statistical comparisons.

Key areas explored:
- Overall customer churn distribution.
- Gender and senior citizen analysis.
- Customer tenure and churn.
- Contract type and churn.
- Monthly charges and churn.
- Payment method and churn.
- Internet service and churn.

### 4. Feature Engineering and Model Development

- Separated input features and target variable.
- Encoded categorical variables using One-Hot Encoding.
- Scaled numerical features using StandardScaler.
- Split data into training and testing sets using stratification.
- Implemented preprocessing and classification pipelines.

**Machine Learning Models Compared:**
1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

### 5. Model Evaluation

Evaluated the models using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix
- ROC Curve

The final model was selected by considering recall, F1-score, and ROC-AUC rather than relying only on accuracy.

### 6. Feature Importance and Interpretation

Used permutation importance to identify features that influence model performance, with recall as the evaluation metric.

This helps understand which customer attributes are useful for identifying potential churn.

### 7. Interactive Prediction Demonstration

Created an interactive prediction interface directly inside Jupyter Notebook using IPyWidgets.

The demonstration allows users to:

- Enter or select customer attributes.
- Generate customer churn predictions.
- View the predicted class (Churn or No Churn).
- View the estimated churn probability.

The trained model pipeline is saved using Joblib for reuse.

**Note:** Model probabilities are estimates and do not guarantee actual customer behaviour.

## Business Insights and Recommendations

The analysis can help businesses:

- Identify customer segments with higher churn rates.
- Monitor customers with shorter service tenure.
- Understand churn patterns across different contract types.
- Examine the relationship between monthly charges and churn.
- Identify payment methods and service categories associated with higher churn.

**Potential Retention Strategies:**

- Offer suitable long-term contract incentives.
- Improve onboarding and support for new customers.
- Review pricing and service packages.
- Provide targeted customer support to high-risk segments.
- Monitor customer satisfaction and service complaints.

These are analytical recommendations. Observed relationships do not establish causation.

## Limitations

- Predictions depend on the quality and representativeness of the available dataset.
- Customer behaviour may change over time.
- The model may not generalize equally well to every customer segment.
- Predicted probabilities are not guarantees.
- Business decisions should include human review and additional customer context.

## Future Scope

- Experiment with additional classification algorithms.
- Perform hyperparameter tuning.
- Optimize prediction thresholds based on business requirements.
- Explore explainability techniques such as SHAP.
- Integrate the model with a business intelligence dashboard.
- Evaluate the model on newer customer data.

## Author

**Saurabh Bagul**

Artificial Intelligence & Data Science Student

GitHub: [Sauurabh17](https://github.com/Sauurabh17)

LinkedIn: [Saurabh Bagul](https://linkedin.com/in/saurabh-bagul-9343b6218)

## Acknowledgement

- IBM Telco Customer Churn Dataset.
- Python and Scikit-learn documentation.
- Open-source Python libraries used in this project.

---


