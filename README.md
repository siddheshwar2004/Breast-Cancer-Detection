# Breast-Cancer-Detection
This project uses machine learning to classify breast tumors as malignant or benign using the Breast Cancer Wisconsin dataset. Models like KNN, Logistic Regression, and Naive Bayes are applied, with K-Fold Cross Validation ensuring reliable evaluation and improved prediction accuracy.

🎯 Objectives
Perform data preprocessing and feature scaling
Train multiple machine learning models
Compare model performance
Apply K-Fold Cross Validation for reliable evaluation
Achieve high accuracy in cancer prediction
📊 Dataset Information
Dataset: Breast Cancer Wisconsin (Diagnostic)
Total Samples: 569
Features: 30 numerical features
Target Classes:
0 → Malignant (Cancerous)
1 → Benign (Non-Cancerous)
⚙️ Algorithms Used
🔹 K-Nearest Neighbors (KNN)

Classifies data points based on the majority class of nearest neighbors.

🔹 Logistic Regression

Uses probability to classify data into binary categories.

🔹 Naive Bayes

Applies probabilistic approach based on Bayes’ theorem.

🔁 Model Validation
✅ K-Fold Cross Validation
Dataset is divided into multiple folds
Model is trained and tested multiple times
Final accuracy is calculated as the average

This ensures better reliability and reduces overfitting.

📈 Results
Logistic Regression achieved consistent high accuracy
KNN performance depends on optimal K value
Naive Bayes provided fast predictions with slightly lower accuracy
Cross-validation improved model evaluation reliability
🛠️ Technologies Used
Python
NumPy
Pandas
Matplotlib / Seaborn
Scikit-learn
🚀 Future Improvements
Hyperparameter tuning (GridSearchCV)
Add more advanced models (SVM, Random Forest)
Build a web app using Streamlit or Flask
Deploy the model for real-world use
