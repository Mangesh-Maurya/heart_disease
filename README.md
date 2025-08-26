❤️ Heart Disease Prediction
🎯 Objective

The aim of this project is to build a system that predicts whether a patient is likely to have heart disease based on clinical and health-related features. By leveraging machine learning models, this project assists in early detection and preventive healthcare decision-making.

📊 Dataset

The dataset contains 1190 patient records with 11 features and a target column (target).

Columns Description:

age → Age in years

sex → 0 = Female, 1 = Male

chest pain type → (1 = Typical Angina, 2 = Atypical Angina, 3 = Non-anginal Pain, 4 = Asymptomatic)

resting bp s → Resting blood pressure (mm Hg)

cholesterol → Serum cholesterol (mg/dl)

fasting blood sugar → 1 if > 120 mg/dL, else 0

resting ecg → 0 = Normal, 1 = Abnormal, 2 = Probable LVH

max heart rate → Maximum heart rate achieved

exercise angina → 0 = No, 1 = Yes

oldpeak → ST depression induced by exercise

ST slope → 1 = Upward, 2 = Flat, 3 = Downward

target → 0 = Normal, 1 = Heart Disease (Label)

🔎 Data Preprocessing

Converted categorical values to numeric using Label Encoding.

Handled missing values using SimpleImputer (strategy='mean').

Split dataset into train (80%) and test (20%) sets.

🏗️ Model Building

Two machine learning models were applied and compared:

1️⃣ Logistic Regression

Accuracy: 85.29%

Pros: Simple, interpretable baseline model.

Cons: Convergence warning → model struggled with dataset scaling.

2️⃣ Decision Tree Classifier

Accuracy: 89.92%

Pros: Better performance, interpretable rules.

Cons: Can overfit without tuning.

✅ Decision Tree outperformed Logistic Regression in this dataset.

📈 Results & Insights

Decision Tree achieved the best accuracy (~90%).

Features like chest pain type, cholesterol, resting bp, and ST slope were strong predictors.

Logistic Regression provided a solid baseline but was less accurate.

⚙️ Tech Stack

Language: Python 🐍

Libraries: Pandas, NumPy, Scikit-learn

Models: Logistic Regression, Decision Tree Classifier

🚀 Future Improvements

Apply Random Forest, SVM, and XGBoost for better performance.

Perform hyperparameter tuning on Decision Tree to avoid overfitting.

Implement feature scaling to improve Logistic Regression results.

Deploy the model using Flask/Streamlit web app for real-time predictions.
