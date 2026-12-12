phase 1 : Machine Learning Fundamental & Python
--------------------------------------------------------
Step 1: Introduction to Machine Learning
    1. What is a Machine Learning ? 
        - Machine Learning is a branch of Artificial Intelligence (AI) that enables computer
          to Learn pattern from data and make prediction or decision without being explicitly
          programer for every day.
        
        - Example : 
            1. Email Span Detection
                - Ml Learn to identify whether an email is span or Not Span
            2. Movie Recommendation
                - ML recommends movies based on your interests and viewing history.
            3. Fraud Detection
                - ML identifies unusual financial transactions.
            4. House Price Prediction 
                - ML predicts house prices using area, location, rooms and other features.

Step 2.
    1.  Ml Introduction : 
        - AI vs ML, regression, prediction, model, algorithms
    
    2. Types of ML :
        - Supervised, Unsupervised, Reinforcement Learning; regression vs classification
    
    3. ML Algorithms :
        - Linear, Logistic, Decision Tree, Random Forest , SVM, KNN, Naive Bayes, Boosting, K-Means

    4. Mathematics :
        - Statistics, Probability, Mean, Median, Variance, Standard Deviation, Correlation, Linear Algebra, Calculus, Gradient Descent

    5. Python for ML : 
        - NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn
    
---------------------------------------------------------------------------------------------------------------------
phase 2:
---------------------------------------------------------------------------------------------------------------------
Step 1: 
    1. Data Collection and EDA
        1. Data Collection : 
            - CSV, Excel, SQL, APIs, data sources
        
        2. Data Loading :
            - read_csv(), head(), tail(), info(), describe(), shape, dtypes

        3. EDA 
            - Univariate, Bivariate, Multivariate Analysis, Histograms, Boxplots, Scatterplots, Heatmaps

-----------------------------------------------------------------------------------------------------------------------
phase 3: 
-----------------------------------------------------------------------------------------------------------------------
Step 1:
    1. Data Cleaning :
        - Missing Value : isna(), or isnull()
        - duplicates : duplicated() or duplicated().sum()
        - inconsistent data,
        - outliers
    
    2. Data Transformation : 
        - Log
        - Square Root
        - Power Transformation
        - Binning

    3. Encoding :
        - Label 
        - Ordinal
        - One-Hot
        - Frequency
        - Target Encoding
    
    4. Feature Scaling : 
        - StandardScalar, MinMaxScaler, RobustScaler, MaxAbsScaler, Normalization
    
    5. Feature Engineering :
        - Feature creation, extraction, interaction, data features, feature selection

-------------------------------------------------------------------------------------------------------------------------
Phase 4 : 
-------------------------------------------------------------------------------------------------------------------------
Step 1 : Data Preparation
    1. X and y selection : 
        - Feature, target, remove Id and leakage

    2. Train-Test Split :
        - 70:30, 80:20, 90:10, random_state

    3. Validation : 
        - Holdout, K-Fold, Stratified K-Fold, Repeated K-Fold, cross-validation

-------------------------------------------------------------------------------------------------------------------------
Phase 5 : 
-------------------------------------------------------------------------------------------------------------------------
Step 1 : Model selection and Training
    
    1. Model Selection : 
        - Algorithm Selection and baseline
    
    2. Model Intelligence :
        - Model Parameters, default vs custom

    3. Model Training :
        - .fit()
        - batch learning
        - iterative learning
        - pipeline
    
    4. Prediction :
        - .predict()
        - . fit_predict()
        - .transform()
        - .new house prediction
    
-------------------------------------------------------------------------------------------------------------------------
Phase 7 : 
-------------------------------------------------------------------------------------------------------------------------
Step 1: Model Evaluation 

    1. Evaluation Metrics : 
        - MAE (mean absolute error)
        - MSE (mean squared error)
        - RMSE (root mean squared error)
        - R2 (root squared)
        - Adjusted R2 (Adjusted root squared)
        - MAPE (mean absolute percentage error)
    
    2. Error Analysis : 
        - Residual plot, actual vs predicted, error distribution
    
    3. Performance Analysis :
        - Overfitting, Underfitting, Bias-Variance, learning curves

-------------------------------------------------------------------------------------------------------------------------
Phase 7 : 
-------------------------------------------------------------------------------------------------------------------------
Step 1 : Model Optimization
    1. Hyperparameter Tuning : 
        - GridSearchCV, RandomizedSearchCV, Bayesian Optimization

    2. Feature Selection : 
        - Filter, Wrapper, Embedded, RFE, SelectKBest, Lasso

    3. Model Comparison : 
        - Cross-validation, ensemble methods, stacking, voting, best model selection
    
-------------------------------------------------------------------------------------------------------------------------
Phase 8 : 
-------------------------------------------------------------------------------------------------------------------------
Step 1 : Model Saving and Deployment
    
    1. Model Serialization :
        - Pickle, Joblib, model versioning

    2. Deployment :
        - StreamLit, FastAPI, Decker

    3. Prediction API :
        - REST API, Pydantic, input validation, JSON, frontend integration

-------------------------------------------------------------------------------------------------------------------------
Phase 9 : 
-------------------------------------------------------------------------------------------------------------------------
Step 1 : Industry level ML:

    1. MLOps & Monitoring : 
        - MLflow, experiment tracking, data drift, concept drift, model monitoring, retraining, CI/CD

=======================================================================================================================================