🧠 BREAST CANCER PREDICTION USING LOGISTIC REGRESSION



🚀 MACHINE LEARNING ALGORITHMS SERIES – PROJECT 07



\---



📌 PROJECT OVERVIEW



This project focuses on predicting breast cancer diagnosis using Logistic Regression, a supervised Machine Learning classification algorithm.



The model classifies tumors into two categories:



\- Benign (0): Non-cancerous tumor

\- Malignant (1): Cancerous tumor



The main objective is to build a Machine Learning model that can classify breast cancer cases using tumor-related numerical features.



🎯 PROJECT OBJECTIVES



\- Understand Logistic Regression.

\- Perform Exploratory Data Analysis (EDA).

\- Clean and preprocess the dataset.

\- Apply Feature Scaling.

\- Train a Logistic Regression model.

\- Evaluate model performance using classification metrics.

\- Visualize model performance.

\- Save and reload the trained model.



📂 DATASET INFORMATION



Dataset Name: Breast Cancer Wisconsin (Diagnostic) Dataset



Dataset Source: UCI Machine Learning Repository



\- Total Records: 569

\- Total Features: 30

\- Target Column: Diagnosis

\- Classification Type: Binary Classification



Target Values:



Value| Diagnosis

0| Benign

1| Malignant



🛠️ TECHNOLOGIES USED



\- Python

\- NumPy

\- Pandas

\- Matplotlib

\- Seaborn

\- Scikit-learn

\- Jupyter Notebook

\- Joblib



🤖 MACHINE LEARNING ALGORITHM



Logistic Regression



Logistic Regression is a supervised Machine Learning algorithm used for classification problems.



It uses the Sigmoid Function to convert predicted values into probabilities between 0 and 1.



Sigmoid Function:



\[

\\sigma(z)=\\frac{1}{1+e^{-z}}

]



🔄 PROJECT WORKFLOW



1\. Import Required Libraries

2\. Load Dataset

3\. Data Understanding

4\. Data Cleaning

5\. Exploratory Data Analysis

6\. Diagnosis Encoding

7\. Correlation Analysis

8\. Feature and Target Separation

9\. Train-Test Split

10\. Feature Scaling

11\. Model Training

12\. Model Prediction

13\. Model Evaluation

14\. Confusion Matrix

15\. Classification Report

16\. ROC-AUC Analysis

17\. Precision-Recall Curve

18\. Feature Coefficients Analysis

19\. Model Saving and Loading

20\. Prediction Results Export



📊 MODEL PERFORMANCE



Final Model Evaluation Results



Evaluation Metric| Score

Accuracy| 96.49%

Precision| 97.50%

Recall| 92.86%

F1 Score| 95.12%

ROC-AUC Score| 99.60%



📈 VISUALIZATIONS



The following visualizations were generated during the project:



\- Diagnosis Distribution

\- Correlation Heatmap

\- Feature Distribution

\- Boxplot Analysis

\- Confusion Matrix

\- ROC Curve

\- Precision-Recall Curve

\- Feature Coefficients

\- Actual vs Predicted Visualization



📁 PROJECT STRUCTURE



Logistic\_Regression\_07/

│

├── dataset/

│   ├── wdbc.data

│   └── wdbc.names

│

├── notebooks/

│   └── Logistic\_Regression.ipynb

│

├── graphs/

│   ├── diagnosis\_distribution.png

│   ├── correlation\_heatmap.png

│   ├── feature\_distributions.png

│   ├── boxplot\_analysis.png

│   ├── confusion\_matrix.png

│   ├── roc\_curve.png

│   ├── precision\_recall\_curve.png

│   ├── feature\_coefficients.png

│   ├── feature\_coefficients.csv

│   ├── actual\_vs\_predicted.png

│   ├── prediction\_results.csv

│   └── model\_performance.csv

│

├── model/

│   ├── logistic\_regression\_model.pkl

│   └── scaler.pkl

│

├── reports/

│

├── README.md

├── requirements.txt

└── .gitignore



⚙️ HOW TO RUN THE PROJECT



Step 1: Clone Repository



git clone YOUR\_GITHUB\_REPOSITORY\_URL



Step 2: Install Required Libraries



pip install -r requirements.txt



Step 3: Open Jupyter Notebook



jupyter notebook



Step 4: Open "Logistic\_Regression.ipynb" and run the cells.



💾 MODEL SAVING



The trained model and StandardScaler are saved using Joblib.



\- "logistic\_regression\_model.pkl"

\- "scaler.pkl"



These files can be loaded later to make predictions without retraining the model.



🏆 CONCLUSION



This project demonstrates the implementation of Logistic Regression for breast cancer classification.



The model achieved 96.49% accuracy and a 99.60% ROC-AUC score on the test dataset.



This project helped in understanding classification algorithms, data preprocessing, model evaluation, and Machine Learning workflows.



Note: This is an educational Machine Learning project and is not intended for clinical diagnosis or medical decision-making.



\---



👩‍💻 AUTHOR



Shubhangi Salunke



Machine Learning Algorithms Series – Project 07



⭐ If you find this project useful, consider giving this repository a star!

