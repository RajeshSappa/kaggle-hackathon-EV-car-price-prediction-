EV Purchase Prediction
Project Overview
This project predicts whether a customer is likely to purchase an Electric Vehicle (EV) using machine learning.
The project was developed as part of the Kaggle Playground Series S6E9 – Predicting Electric Vehicle Purchases competition. The main objective is to build a classification model that produces purchase probabilities and performs well according to the ROC-AUC evaluation metric.
Dataset
The dataset contains customer-related features used to predict the target variable:
- Target: Will_Buy_EV
- Yes → Customer will buy an EV
- No → Customer will not buy an EV
The dataset is divided into:
- train.csv – Training data
- test.csv – Test data
- sample_submission.csv – Kaggle submission format
Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook
- Kaggle
Machine Learning Workflow
The project follows these major steps:
1. Data Loading
2. Exploratory Data Analysis (EDA)
3. Missing Value and Duplicate Checking
4. Numerical and Categorical Feature Identification
5. Categorical Feature Encoding
6. Train-Validation Split
7. Model Training
8. Model Evaluation
9. ROC-AUC Analysis
10. Final Model Training
11. Test Prediction
12. Kaggle Submission
Model
The primary model used in this project is XGBoost Classifier.
Model configuration:
- n_estimators = 200
- learning_rate = 0.03
- max_depth = 7
- random_state = 21
Model Performance
The model achieved approximately:
- Validation Accuracy: 89.77%
- ROC-AUC: 0.9406
ROC-AUC was used as the primary evaluation metric because the competition evaluates the model based on its ability to distinguish between EV buyers and non-buyers.
Prediction
The final model generates probabilities for the positive class (Yes) rather than hard class predictions.
The final submission contains:
- id
- Will_Buy_EV
where Will_Buy_EV represents the predicted probability of a customer purchasing an EV.
Project Structure
EV-Purchase-Prediction/
│
├── EV_Car_Kaggle.ipynb
├── final_submission.csv
├── README.md
└── requirements.txt

Conclusion
This project demonstrates an end-to-end machine learning workflow for a binary classification problem, including data preprocessing, feature encoding, model development, evaluation using ROC-AUC, and preparation of predictions for Kaggle submission.
