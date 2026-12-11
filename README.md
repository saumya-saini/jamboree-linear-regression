# Jamboree - Admission Prediction (Linear Regression)

## Overview

Analyzed Jamboree admission data to understand the factors influencing graduate admission chances and identify the relationship between students' academic profiles and their likelihood of admission.

Developed a Multiple Linear Regression model to predict the Chance of Admit based on academic performance, university ratings, statement of purpose, letters of recommendation, and research experience.

The project also explored regularization techniques, including Ridge and Lasso Regression, to evaluate model performance and understand the impact of feature coefficients.

## Dataset

The dataset contains student academic and profile-related information, including features such as:

* GRE Score
* TOEFL Score
* University Rating
* Statement of Purpose (SOP)
* Letter of Recommendation (LOR)
* CGPA
* Research Experience
* Chance of Admit (target variable)

The dataset was used to analyze relationships between student profiles and admission probability and develop a regression model for predicting admission chances.

## Objective

* Understand the factors influencing graduate admission chances.
* Analyze relationships between academic and profile-related variables.
* Perform exploratory data analysis to identify important patterns and correlations.
* Prepare the dataset through data preprocessing and feature scaling.
* Build a Multiple Linear Regression model to predict Chance of Admit.
* Explore Ridge and Lasso Regression to understand regularization.
* Evaluate model performance using regression evaluation metrics.
* Examine regression assumptions and residual behaviour.
* Generate insights to understand the factors associated with admission outcomes.

## Key Analysis

* Exploratory Data Analysis (EDA)
* Data Cleaning and Preprocessing
* Removal of Unnecessary Identifier Column (`Serial No.`), if present
* Correlation Analysis
* Feature Relationship Analysis
* Train-Test Split (80:20)
* Feature Scaling using StandardScaler
* Multiple Linear Regression Model Development
* Regularization Techniques:
    * Ridge Regression
    * Lasso Regression
* Hyperparameter Analysis (Alpha)
* Model Evaluation:
    * R² Score
    * RMSE
* Regression Assumption Testing:
    * Linearity
    * Multicollinearity
    * Homoscedasticity
    * Normality of Residuals
* Residual Analysis
* Breusch-Pagan Test
* Jarque-Bera Test
* Q-Q Plot Analysis

## Model Performance

Ridge Regression was evaluated using different regularization strengths (alpha values).

The following results were obtained:

| Alpha | RMSE | R² Score |
|---|---:|---:|
| 0.01 | 0.06086 | 0.81884 |
| 0.1 | 0.06086 | 0.81883 |
| 1.0 | 0.06087 | 0.81879 |

The Ridge Regression model achieved an R² score of approximately 0.819, indicating that it explained around 81.9% of the variation in the target variable.

The RMSE of approximately 0.061 indicates a relatively small prediction error on the target variable's scale.

The results also showed that changing the regularization strength within the tested range had very little impact on model performance.

## Key Insights

* Academic performance indicators such as GRE, TOEFL, and CGPA are important variables to investigate when understanding admission chances.
* Feature scaling was performed to standardize numerical features before model development.
* Ridge Regression helped examine the effect of L2 regularization on model coefficients.
* Different alpha values produced very similar RMSE and R² scores.
* The model achieved an R² score of approximately 0.82, indicating a reasonably strong relationship between the input features and admission chances.
* Regression diagnostic tests identified deviations from some of the classical linear regression assumptions.
* The analysis highlighted the importance of examining residuals and model assumptions rather than relying solely on predictive performance.

## Model Interpretation (Business Understanding)

### Model Evaluation

The regression model was evaluated using R² and RMSE to understand its predictive performance.

* R² measures the proportion of variation in the target variable explained by the model.
* RMSE measures the average magnitude of prediction errors, with greater penalties for larger errors.
* Ridge Regression introduces L2 regularization to reduce the magnitude of model coefficients and help control model complexity.

### Regression Diagnostics

Additional statistical tests were conducted to examine regression assumptions.

**Breusch-Pagan Test**

* LM Statistic: 25.1559
* p-value: 0.000712

The low p-value indicates evidence of heteroscedasticity, suggesting that the variance of residuals is not constant across observations.

**Jarque-Bera Test**

* JB Statistic: 190.0989
* p-value: 5.2548 × 10⁻⁴²

The result indicates that the residuals deviate significantly from a normal distribution. The Q-Q plot also showed deviations from normality.

These findings highlight the importance of regression diagnostics when interpreting model results.

### Business Interpretation

The model can help educational consultants and prospective students understand how academic and profile-related factors are associated with graduate admission chances.

By analyzing variables such as GRE scores, TOEFL scores, CGPA, university ratings, and research experience, the model provides a data-driven approach to estimating admission probability.

However, admission decisions involve several factors beyond the variables included in the dataset. Therefore, predictions should be treated as estimates rather than guarantees of admission.

## Admission Insights

* Academic performance and student profiles provide useful information for understanding admission chances.
* Standardizing features helps ensure that variables measured on different scales can be used effectively in regression modelling.
* Regularization techniques help control coefficient magnitudes and can improve model stability.
* Regression assumptions play an important role in interpreting model reliability.
* A strong R² score does not automatically guarantee that all regression assumptions are satisfied.
* Admission predictions should be interpreted alongside other qualitative factors considered by universities.

## Tools Used

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn
* Statsmodels
* Multiple Linear Regression
* Ridge Regression
* Lasso Regression
* Regression Evaluation Metrics
* Statistical Hypothesis Testing

## Business Impact

* Helps estimate graduate admission chances using student profile data.
* Identifies relationships between academic performance and admission outcomes.
* Supports data-driven guidance for prospective graduate students.
* Demonstrates the application of regression modelling and regularization techniques.
* Highlights the importance of statistical assumptions and residual diagnostics in predictive modelling.
* Establishes a foundation for further experimentation with regression algorithms and model improvement.

By applying statistical analysis and machine learning techniques to student admission data, educational consultants and prospective students can gain a better understanding of the factors associated with graduate admission outcomes and make more informed academic planning decisions.
