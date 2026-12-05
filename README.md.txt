# Credit Scoring Model

## Project Overview
This project focuses on building a Machine Learning model to predict whether a credit card customer is likely to default on their payment next month.

The model uses customer information, repayment history, bill amounts, and previous payment details to make predictions.

## Dataset
- Dataset: UCI Default of Credit Card Clients
- Total Records: 30,000
- Features: 23
- Target: Default payment next month (0 = No Default, 1 = Default)

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Imbalanced-learn
- Matplotlib
- Seaborn

## Project Workflow
1. Data collection
2. Data cleaning and preprocessing
3. Exploratory data analysis
4. Train-test splitting
5. Feature scaling using StandardScaler
6. Handling class imbalance
7. Random Forest model training
8. Hyperparameter tuning
9. Model evaluation
10. Saving the trained model and scaler

## Machine Learning Algorithm
Random Forest Classifier

## Model Evaluation
The model was evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

### Final Model Results
- Accuracy: Approximately 80.13%
- Precision (Default class): Approximately 55.6%
- Recall (Default class): Approximately 50.5%
- F1-score (Default class): Approximately 52.9%

## Project Files
- `Credit_Scoring_Model.ipynb` – Complete project notebook
- `credit_scoring_model.pkl` – Trained machine learning model
- `credit_scaler.pkl` – Fitted feature scaler

## Conclusion
This project demonstrates how machine learning can be used to predict credit card payment defaults. It also highlights the importance of handling imbalanced datasets and evaluating models using multiple performance metrics.