# Student Habits vs Academic Performance

A machine learning project that predicts a student's exam score from their daily habits (study time, attendance, mental health, sleep, part-time job).

## Project structure

```
student-habits-performance/
├── data/student_habits_performance.csv   # dataset (1000 students)
├── notebooks/notebook.ipynb              # analysis + model training
├── models/best_model.pkl                 # saved best model
├── app.py                                # Streamlit web app
└── requirements.txt                      # libraries
```

## Installation

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## Usage

**Notebook:** open `notebooks/notebook.ipynb` in VS Code, select the `.venv` kernel, then click **Run All**.

**Web app:**

```powershell
.\.venv\Scripts\python.exe -m streamlit run app.py
```

Then open http://localhost:8501.

## Results

8 regression models were tuned with `GridSearchCV` (5-fold cross-validation) and evaluated on the test set
(182 students, `random_state=42`, so the results are reproducible).

| Model             | RMSE (test) | MAE  | R² (test) | RMSE (cross-validation) |
|-------------------|-------------|------|-----------|-------------------------|
| Random Forest     | 7.10        | 5.69 | 0.81      | 7.80                    |
| Gradient Boosting | 7.14        | 5.71 | 0.81      | 7.55                    |
| Lasso             | 7.19        | 5.72 | 0.81      | 7.38                    |
| **Linear Regression** | **7.19** | **5.72** | **0.81** | **7.38**            |
| Ridge             | 7.19        | 5.73 | 0.81      | 7.38                    |
| SVR               | 7.26        | 5.79 | 0.81      | 7.40                    |
| Decision Tree     | 7.99        | 6.28 | 0.76      | 9.27                    |
| KNN               | 8.44        | 6.81 | 0.74      | 8.75                    |

The saved model (`models/best_model.pkl`) is **Linear Regression**. Six models perform almost the same on the test set,
and the linear models are the best in cross-validation; Linear Regression is the simplest of them (no hyperparameters)
and its coefficients are easy to interpret. It predicts the exam score with an average error of about 7 points.

**Study hours** is by far the most important factor (correlation 0.82), followed by **mental health** (0.32).
