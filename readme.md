<!-- Project Title -->

Heart Disease Prediction using machine learning

<!-- Objective -->
I wamt to predict the person has heart disease or not using machine learning by analyzing the health data.


<!-- Dataset Info -->
This data set is provided by internship company.it has 1190 rows and 12 columns.column available age(Age of the patient),sex(1=male,0=female),chest pain type(0-3[type of the pain]),resting bp s(resting blood pressure), cholesterol(serum cholestrol in mg/dl),fasting blood sugar(1=true,0=no),resting ecg(ECG result(0-2)),max heart rate(Maximum heart rate achieved),exercise angina(1=yes,0=no),old peak(ST depression during exercise),ST slope9(0-2 slop of the St segment),target(1=has heart disease,0=no disease)


<!-- Step I followed -->
1. I import the libraries to work with table data and perform numerical operations .I loaded the dataset using pandas.the dataset contains the info about the patients,stores it in a dataframe called df,Checked the few rows of the datset,also checks total number of the rows and columns in the dataset,I use info() to print the data type of the columns and than i check if any column has any missing values

2. I check if all the columns are numeric with the help of dtype().it result that all are numeric so i dont need to encode the data.

3. I split the data into X(input features) and y(target),where the target column represent the patient has a heart disease or not.

4. I split the data into 80% of training and 20% of testing using sklearns train_test_split.this help to evaluate the unseen data

5. I use logistic regression because it is simple and easy for the binary classification to predict the disease

6. I used accuracy and confusion matrix,Accuracy shows how many predictis were right and the confusion matrix gives detailed info about true/false positive and negative

<!-- What i learned -->
1. I learned to train model to predict outcomes on the data.
2. I learn to measure the model's performance using accuracy and confusion matrix.Accuracy shows how many predictis were right and the confusion matrix gives detailed info about true/false positive and negative.

<!-- Results -->

-Accuracy of the model get  0.8319327731092437 that means 83.19% it is accurate.It correctly predicted most cases, but missed 19 people who actually had heart diseases

-confusion matrix output :[[ 86  21]
                           [ 19 112]]
                           it means (no disease)86 true negative,21 false positive
                           (disease)19 false negative,112 true positive


<!-- Author -->
"Apurva Guleria"
ML intern at Unified Mentor