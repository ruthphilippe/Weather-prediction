# 🌦️ Weather Prediction with Machine Learning

This project applies **machine learning** to real weather data in order to **predict whether it will rain tomorrow at Heathrow**.  
It’s a time-series classification problem where today’s weather conditions are used to forecast rain the next day.

---

## 🚀 Project Overview
- ✅ Data cleaning & preprocessing (date parsing, feature engineering)  
- ✅ Created a binary target (`RainTomorrow`: 1 if tomorrow’s precipitation > 0, else 0)  
- ✅ Train/test split respecting time (80% train, 20% test)  
- ✅ Built a **Gradient Boosting Classifier** (HistGradientBoostingClassifier)  
- ✅ Evaluated performance with Accuracy, F1 Score, Confusion Matrix, and ROC Curve  

---

Results

Accuracy: ~0.70

F1 Score: (depends on balance, usually 0.6–0.7)

ROC AUC: ~0.71 ✅ (better than random guessing at 0.5)

ROC Curve Example

The ROC curve shows that the model performs significantly better than random guessing.
