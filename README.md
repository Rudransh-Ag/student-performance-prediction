# 🎓 Student Performance Prediction

A machine learning project to predict whether a student will **pass or fail**
based on personal, social, and academic features.

## 📁 Dataset
- **Source:** UCI Machine Learning Repository
- **File:** student-mat.csv (Math course)
- **Size:** 395 students, 33 features

## 🔍 Features Used
- Demographics: age, sex, address
- Family: parent education, family size
- Habits: study time, going out, alcohol use
- Academic: past failures, absences, extra support

## 🤖 Models Trained
| Model | Accuracy |
|-------|----------|
| Logistic Regression | ~80% |
| Random Forest | ~85% |
| Gradient Boosting | ~83% |
| Random Forest (Tuned) | ~87% |

## 📊 Key Insights
- Students who **go out more** tend to fail
- **More study time** correlates with higher grades
- **Past failures** is the strongest predictor

## 🗂️ Project Structure
├── student_performance.ipynb   # Main notebook
├── student-mat.csv             # Dataset
├── student_model.pkl           # Saved model
├── scaler.pkl                  # Saved scaler
├── roc_curve.png               # ROC curve plot
├── insight_goout.png           # Insight plot 1
├── insight_studytime.png       # Insight plot 2
└── README.md                   # This file