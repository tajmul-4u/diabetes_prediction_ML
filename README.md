 # 🩺 Diabetes Prediction Analysis

This project performs an **analysis and prediction of diabetes** using health-related indicators.  
The primary objective is to build and evaluate classification models that can predict the likelihood of diabetes based on medical and lifestyle factors.

---

## 📂 Dataset
- **File:** `diabetes_dataset.csv`  
- **Features include:**  
  - Age  
  - BMI  
  - Fasting Blood Glucose  
  - HbA1c  
  - Blood Pressure  
  - Cholesterol levels  
  - Lifestyle factors (Smoking, Alcohol, Physical Activity, etc.)  

- **Target Variable:**  
  - **`Diabetes`** (binary classification)  
  - Derived from **HbA1c ≥ 6.5** threshold.  

---

## 🔄 Analysis Workflow

### 1. Data Loading & Preprocessing
- Loaded dataset using **pandas**.  
- Applied **Label Encoding** for categorical variables:
  - `Sex`, `Ethnicity`, `Physical Activity Level`, `Alcohol Consumption`, `Smoking Status`.  
- Filled missing values in `Alcohol_Consumption` with **mode**.  
- Dropped unnecessary columns:  
  - `Unnamed: 0`, original categorical columns.  
- Created a **binary target variable** `Diabetes`.

### 2. Feature Selection
- Explored feature correlations with HbA1c.  
- Identified strongest predictors for diabetes classification.

### 3. Model Selection
Implemented and compared:  
- **Support Vector Classifier (SVC)**  
- **K-Nearest Neighbors (KNN)**  
- **Gradient Boosting Classifier (GBC)**  

### 4. Model Training & Evaluation
- Split dataset into **train/test sets**.  
- Evaluated models using:  
  - Accuracy  
  - Precision  
  - Recall  
  - F1-Score  

### 5. Hyperparameter Tuning
- Used **GridSearchCV** for SVC and KNN.  
- Gradient Boosting excluded due to technical issue during tuning.  

### 6. Final Model Selection
- Compared tuned models.  
- Selected **Best Model**:  
  - **[Insert Best Model Name]**  
  - **Final Accuracy: [Insert Accuracy Value]**  

---

## ✅ Key Findings
- Successfully preprocessed categorical and missing data.  
- Binary target variable `Diabetes` created using HbA1c threshold.  
- Initial models showed promising results.  
- Hyperparameter tuning improved accuracy for SVC and KNN.  
- Best-performing model: **[Insert Best Model Name]**.  

---

## 🚀 Next Steps
- Experiment with **feature selection techniques** for optimization.  
- Explore additional classifiers (e.g., Random Forest, XGBoost, Logistic Regression).  
- Adjust HbA1c threshold based on **clinical guidelines**.  
- Fix Gradient Boosting tuning issue for inclusion in future iterations.  

---

## 💻 How to Run
1. Upload `diabetes_dataset.csv` to `/content/` in Google Colab.  
2. Run notebook cells sequentially.  
3. Review model performance metrics in the output.  

---

## 📌 Dependencies
- Python 3.x  
- pandas  
- numpy  
- scikit-learn  
- matplotlib / seaborn  

Install requirements:  
```bash
pip install pandas numpy scikit-learn matplotlib seaborn


📊 Example Results (to be updated)


Model Evaluation Metrics:
Model: SVC
  Accuracy: 0.7745
  Precision: 0.7745
  Recall: 1.0000
  F1-score: 0.8729
--------------------
Model: KNeighborsClassifier
  Accuracy: 0.7350
  Precision: 0.7747
  Recall: 0.9277
  F1-score: 0.8443
--------------------
Model: GradientBoostingClassifier
  Accuracy: 0.7755
  Precision: 0.7753
  Recall: 1.0000
  F1-score: 0.8734


🏆 Author

Developed by [Tajmul Islam]
Inspired by real-world healthcare predictive modeling challenges.
