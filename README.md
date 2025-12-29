# HEART DISEASE PREDICTION USING MULTIPLE MACHINE LEARNING MODELS
![Heart Disease Prediction](HeartDisease.png)
## BUSINESS CASE
### BASED ON GIVEN FEATURE AND MESUREMENT PREDICT WHETHER PATIENT WILL HAVE HEART DISEASE OR NOT.
## TASK
### BINARY CLASSIFICATION TASK
### INTRODUCTION OF PROJECT:
Cardiovascular disease or heart disease is the leading cause of death amongst women and men and amongst most racial/ethnic groups in the United States. Heart disease describes a range of conditions that affect your heart. Diseases under the heart disease umbrella include blood vessel diseases, such as coronary artery disease. From the CDC, roughly every 1 in 4 deaths each year are due to heart disease. The WHO states that human life style is the main reason behind this heart problem. Apart from this there are many key factors which warns that the person may/may not getting chance of heart disease.

The term heart disease is often used interchangeably with the term cardiovascular disease. Cardiovascular disease generally refers to conditions that involve narrowed or blocked blood vessels that can lead to a heart attack, chest pain (angina) or stroke.
## DOMAIN ANALYSIS
TARGET COLUMN == HEART DISEASE PRESENT

In this project, we are going to analyze how different features of the dataset affect the presence of heart disease.

#### 1. PATIENT ID:
patient_id is a unique and random identifier assigned to each patient. This column is only used for identification purposes and does not have any impact on heart disease prediction.

#### 2. SLOPE OF PEAK EXERCISE ST SEGMENT:
This feature represents the slope of the peak exercise ST segment obtained from electrocardiography. It indicates the quality of blood flow to the heart during exercise. Different slope values can help identify abnormalities related to heart disease.

#### 3. THAL:
Thal refers to the results of a thallium stress test that measures blood flow to the heart. The possible values are normal, fixed_defect, and reversible_defect. Abnormal thal values are often associated with higher risk of heart disease.

#### 4. RESTING BLOOD PRESSURE:
Resting blood pressure measures the pressure of blood in the arteries when the patient is at rest. High resting blood pressure can lead to various heart-related issues and increases the risk of cardiovascular disease.

#### 5. CHEST PAIN TYPE:
This feature indicates the type of chest pain experienced by the patient. There are four different chest pain types. Certain types of chest pain are strong indicators of heart disease.

#### 6. NUMBER OF MAJOR VESSELS:
This feature represents the number of major blood vessels (0–3) colored by fluoroscopy. A higher number of affected vessels generally indicates a higher chance of heart disease.

#### 7. FASTING BLOOD SUGAR:
This feature indicates whether the patient’s fasting blood sugar level is greater than 120 mg/dl. High fasting blood sugar levels are associated with increased risk of heart disease.
(1 = True, 0 = False)

#### 8. RESTING EKG RESULT:
Resting electrocardiographic results measure the electrical activity of the heart when the patient is at rest. The values include 0, 1, and 2, which represent different levels of abnormality.

#### 9. SERUM CHOLESTEROL:
Serum cholesterol represents the amount of cholesterol present in the blood, measured in mg/dl. High cholesterol levels can lead to blockage of arteries and increase the risk of heart disease.

#### 10. OLDPEAK (ST DEPRESSION):
Oldpeak represents ST depression induced by exercise relative to rest. It is a measure of abnormality in electrocardiograms and is an important indicator of heart disease.

#### 11. SEX:
This feature represents the gender of the patient.
0 = Female  
1 = Male  

#### 12. AGE:
Age of the patient measured in years. Increasing age is one of the major risk factors for heart disease.

#### 13. MAX HEART RATE ACHIEVED:
This feature indicates the maximum heart rate achieved by the patient during exercise, measured in beats per minute. Lower maximum heart rate values are often associated with higher risk of heart disease.

#### 14. EXERCISE INDUCED ANGINA:
This feature indicates whether the patient experiences chest pain during exercise.
0 = No  
1 = Yes  

#### 15. HEART DISEASE PRESENT:
This is the target variable of the dataset.
0 = No heart disease present  
1 = Heart disease present

## EXPLORATORY DATA ANALYSIS
### ANALYSIS ON CATEGORICAL VARIABLES WITH RESPECT TO TARGET VARIABLE (HEART DISEASE)
### OBSERVATION
#### 1. IMPACT OF SLOPE OF PEAK EXERCISE ST SEGMENT ON HEART DISEASE:
* Patients with an upsloping ST segment generally have a lower chance of heart disease.
* Patients with a flat or downsloping ST segment have a higher chance of heart disease.
* This shows that the slope of the peak exercise ST segment plays an important role in predicting heart disease.
#### 2. IMPACT OF THAL ON HEART DISEASE:
* Patients with normal thal test results usually have a lower chance of heart disease.
* Patients with reversible defect thal results have a higher chance of heart disease.
* Patients with fixed defect thal results show a moderate risk of heart disease.
#### 3. IMPACT OF CHEST PAIN TYPE ON HEART DISEASE:
* Patients with asymptomatic chest pain show a higher chance of heart disease.
* Patients with non-anginal pain, typical angina, and atypical angina show comparatively lower chances of heart disease.
* This indicates that chest pain type is an important categorical feature for heart disease prediction.
#### 4. IMPACT OF FASTING BLOOD SUGAR ON HEART DISEASE:
* Patients with fasting blood sugar less than or equal to 120 mg/dl show a higher occurrence of heart disease.
* Patients with fasting blood sugar greater than 120 mg/dl show a comparatively lower occurrence of heart disease.
* This shows that fasting blood sugar is a relevant categorical feature in heart disease prediction.
#### 5. IMPACT OF SEX ON HEART DISEASE:
* Male patients show a higher chance of heart disease compared to female patients.
* Female patients show a comparatively lower chance of heart disease.
* This indicates that sex is an important categorical factor in predicting heart disease.
#### 6. IMPACT OF NUMBER OF MAJOR VESSELS ON HEART DISEASE:
* Patients with zero major vessels show a lower chance of heart disease, although some cases are still observed.
* Patients with one, two, or three major vessels show a higher chance of heart disease.
* This indicates that the number of major vessels is a strong categorical indicator of heart disease.
#### 7. IMPPACT OF RESTING ECG RESULT ON HEART DISEASE:
* Patients with normal resting ECG results show a lower chance of heart disease.
* Patients with abnormal resting ECG results show a higher chance of heart disease.
* This shows that resting ECG result is an important categorical feature in identifying heart disease.
#### 8. IMPACT OF EXERCISE INDUCED ANGINA ON HEART DISEASE:
* Patients who experience exercise-induced angina have a higher chance of heart disease.
* Patients without exercise-induced angina show a lower chance of heart disease.
* This indicates that exercise-induced angina is a significant categorical feature in heart disease prediction.

### ANALYSIS ON NUMERICAL VARIABLES WITH RESPECT TO TARGET VARIABLE (HEART DISEASE)

### OBSERVATION:
#### 1. IMPACT OF RESTING BLOOD PRESSURE ON HEART DISEASE:
* Patients with resting blood pressure in the range of 110 to 150 show a higher chance of heart disease.
* Patients with very low resting blood pressure show a comparatively lower chance of heart disease.
* This indicates that resting blood pressure plays an important role in heart disease prediction.
#### 2. IMPACT OF SERUM CHOLESTEROL ON HEART DISEASE:
* Patients with serum cholesterol levels below 350 mg/dl show a moderate chance of heart disease.
* Patients with serum cholesterol levels above 350 mg/dl show a lower chance of heart disease.
* This indicates that serum cholesterol level is an important numerical factor in heart disease prediction.
#### 3. IMPACT OF OLDPEAK (ST DEPRESSION) ON HEART DISEASE:
* Patients with lower oldpeak values show a lower chance of heart disease.
* Patients with higher oldpeak values show a higher chance of heart disease.
* This shows that oldpeak is a strong numerical indicator of heart disease.
#### 4. IMPACT OF AGE ON HEART DISEASE:
* Patients in the age range of 40 to 70 show a higher chance of heart disease.
* Patients around the age of 60 show the highest risk of heart disease.
* Patients below the age of 30 show a very low chance of heart disease.
#### 5. IMPACT OF MAX HEART RATE ACHIEVED ON HEART DISEASE:
* Patients with a maximum heart rate below 140 show a higher chance of heart disease.
* Patients with maximum heart rate values between 140 and 180 show a moderate chance of heart disease.
* Patients with maximum heart rate above 180 show a very low chance of heart disease.

## MODEL BUILDING
The dataset was first split into training and testing sets using a stratified split to maintain the same proportion of heart disease and non-heart disease cases in both sets. To handle class imbalance, SMOTE (Synthetic Minority Oversampling Technique) was applied only on the training data.

Numerical features were standardized using StandardScaler, where the scaler was fitted on the training data and then applied to the test data to avoid data leakage. This preprocessing pipeline ensured clean, balanced, and unbiased data for effective model training.

## MODEL EVALUATION AND RESULTS
Multiple machine learning models were trained and evaluated, ranging from simple linear models to advanced ensemble techniques. Hyperparameter tuning was performed using GridSearchCV and RandomizedSearchCV to improve model performance and generalization.

The models implemented include Logistic Regression, Support Vector Machine (SVM), Gaussian Naive Bayes, Decision Tree, Random Forest, Gradient Boosting, XGBoost, and an ANN MLP classifier. Among all models, Gradient Boosting achieved the best overall balance between accuracy, precision, recall, and F1-score, making it the most stable and reliable performer.

The final model achieved an accuracy and F1-score of approximately 0.89, with a ROC-AUC score close to 0.90, indicating strong classification performance and good separation between positive and negative classes.

## CONCLUSION
After evaluating all models, the Gradient Boosting Classifier emerged as the best choice for production due to its consistent performance and strong balance between precision, recall, and F1-score. Although tuned XGBoost also performed well, it showed slightly lower recall and less consistency compared to Gradient Boosting.

The model demonstrated strong generalization ability with stable cross-validation performance and achieved perfect recall for the positive class, which is critical in medical prediction tasks where missing true cases can be risky. However, the dataset size was relatively small and limited to basic clinical features, which may restrict performance on unseen real-world data.

Future improvements could include collecting a larger and more diverse dataset, incorporating additional clinical and lifestyle features, and exploring advanced feature engineering or deep learning approaches to further enhance model robustness and accuracy.










