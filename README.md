

# 🎓 Student Marks Predictor

A machine learning project that predicts student exam performance 
(Midterm-I, Midterm-II, and Final) based on assignments, quizzes, 
and previous exam scores.

## 📌 Project Overview

This project analyzes student marks data from 6 datasets and builds 
regression models to answer 3 research questions:

| Research Question | Target |
|---|---|
| **RQ1** | Predict Midterm-I score from assignments & quizzes |
| **RQ2** | Predict Midterm-II score using Midterm-I + assignments |
| **RQ3** | Predict Final score using Midterm-I, Midterm-II, assignments |

## 📁 Project Structure

```
student-marks-predictor/
├── marks_dataset_1.csv   # Raw input data (6 files)
├── marks_dataset_2.csv
├── marks_dataset_3.csv
├── marks_dataset_4.csv
├── marks_dataset_5.csv
├── marks_dataset_6.csv
├── RAW_DATA.csv          # Combined raw data
├── CLEAN_DATA.csv        # Cleaned/imputed data
├── RAW_AND_CLEAN_SIDE_BY_SIDE.csv
├── Untitled5.ipynb       # Main analysis notebook
└── README.md
```

## ⚙️ Models Used

- Dummy Regressor (baseline)
- Simple Linear Regression
- Multiple Linear Regression
- Polynomial Regression (degree 2)

## 📊 Evaluation Metrics

- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)
- R² Score
- Bootstrap 95% Confidence Interval for MAE

## 🛠️ How to Run

1. Clone the repo:
```bash
   git clone https://github.com/your-username/student-marks-predictor.git
   cd student-marks-predictor
```

2. Install dependencies:
```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
```

3. Open the notebook:
```bash
   jupyter notebook Untitled5.ipynb
```

## 📦 Requirements

- Python 3.8+
- pandas, numpy
- scikit-learn
- matplotlib, seaborn
- jupyter
