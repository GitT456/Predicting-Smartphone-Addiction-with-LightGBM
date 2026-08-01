# 📱 SmartMind | Predicting Smartphone Addiction with LightGBM

![Python](https://img.shields.io/badge/Python-3.12-blue?style=for-the-badge&logo=python)
![LightGBM](https://img.shields.io/badge/LightGBM-Gradient%20Boosting-green?style=for-the-badge)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?style=for-the-badge&logo=scikitlearn)
![Kaggle](https://img.shields.io/badge/Kaggle-Competition-20BEFF?style=for-the-badge&logo=kaggle)

---

# 📖 Project Overview

This project was developed for the **Kaggle Playground Series - Season 6 Episode 8**, where the objective is to predict the probability of **smartphone addiction** based on demographic information and smartphone usage behavior.

The solution implements a complete end-to-end Machine Learning pipeline, including data exploration, preprocessing, model training, evaluation, feature importance analysis, and submission generation using **LightGBM**.

---

# 🏆 Competition

**Kaggle Competition**

🔗 https://www.kaggle.com/competitions/playground-series-s6e8

**Competition Goal**

Predict the probability that a user is addicted to smartphones using behavioral and demographic features.

**Evaluation Metric**

- 📈 ROC-AUC (Area Under the ROC Curve)

---

# 📥 Dataset

To keep this repository lightweight, the original competition dataset is **not included**.

Download the dataset directly from the official Kaggle competition page:

🔗 https://www.kaggle.com/competitions/playground-series-s6e8

After downloading, create the following folder structure:

```
input/
├── train.csv
└── test.csv
```

The notebook expects the dataset to be located inside the **input/** directory.

---

# 📂 Dataset Features

The dataset contains information describing user behavior and smartphone usage patterns.

| Feature | Description |
|----------|-------------|
| age | User age |
| daily_screen_time_hours | Daily screen time |
| social_media_hours | Daily social media usage |
| gaming_hours | Daily gaming time |
| work_study_hours | Daily work/study time |
| sleep_hours | Average sleep duration |
| notifications_per_day | Notifications received per day |
| app_opens_per_day | Number of app openings |
| weekend_screen_time | Weekend screen time |
| gender | User gender |
| stress_level | Stress level |
| academic_work_impact | Academic/Work impact |
| addicted_label | Target Variable |

---

# ⚙️ Project Workflow

- 📥 Load training and testing datasets
- 🔎 Exploratory Data Analysis (EDA)
- 🧹 Missing value handling
- 🏷️ Label Encoding for categorical variables
- 📊 Correlation analysis
- ✂️ Feature & Target separation
- 🔁 Stratified 5-Fold Cross Validation
- 🚀 LightGBM model training
- ⏹️ Early Stopping
- 📈 ROC-AUC evaluation
- ⭐ Feature Importance analysis
- 📤 Submission file generation

---

# 🤖 Machine Learning Model

The final solution uses:

- 🌟 LightGBM Classifier

Main advantages:

- Fast training
- High accuracy
- Excellent performance on tabular datasets
- Native support for boosting trees
- Strong generalization capability

---

# 🛠 Technologies Used

- 🐍 Python
- 📊 Pandas
- 🔢 NumPy
- 📉 Matplotlib
- 🎨 Seaborn
- 🤖 Scikit-learn
- ⚡ LightGBM

---

# 📊 Model Evaluation

The competition evaluates submissions using **ROC-AUC**, meaning the model predicts **probabilities** instead of only binary labels.

The model was evaluated using:

- ✅ Stratified 5-Fold Cross Validation
- ✅ ROC-AUC Score
- ✅ Early Stopping
- ✅ Feature Importance

---

# 📈 Feature Importance

The trained LightGBM model identified the following features as the most influential for smartphone addiction prediction:

- 📱 Daily Screen Time
- 📅 Weekend Screen Time
- 🌐 Social Media Usage
- 🔔 Notifications Per Day
- 📲 App Opens Per Day
- 💼 Work/Study Hours
- 🎮 Gaming Hours
- 😴 Sleep Hours

Demographic variables such as age and gender contributed less to the final prediction compared with behavioral smartphone usage patterns.

---

# 📁 Repository Structure

```
├── input/
│   ├── train.csv
│   ├── test.csv
│
├── predictor.ipynb
├── submission.csv
├── README.md
```

---

# 🚀 Results

✔️ Complete Machine Learning Pipeline

✔️ Robust Cross Validation

✔️ LightGBM Gradient Boosting

✔️ Early Stopping

✔️ Probability Prediction

✔️ Kaggle Submission Ready

---

# 🎯 Future Improvements

Possible enhancements include:

- 🔬 Hyperparameter Optimization (Optuna)
- 🧠 Feature Engineering
- 🤝 Model Ensemble
- 🌱 Seed Averaging
- 📊 Feature Selection
- 🏅 Advanced Cross Validation Strategies

---

# 💡 Conclusion

This project demonstrates a complete workflow for solving a binary classification problem using **LightGBM** on structured tabular data.

By combining thorough exploratory analysis, careful preprocessing, stratified cross-validation, and gradient boosting techniques, the model produces accurate probability predictions suitable for Kaggle competitions.

The notebook provides a solid foundation that can be further improved through feature engineering, hyperparameter optimization, and ensemble learning techniques.

---

## ⭐ If you found this project useful, consider giving it a Star!
