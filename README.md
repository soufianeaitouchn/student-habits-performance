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

All 1,000 students are kept: the only missing values are in `parental_education_level`, a column the model does not
use, so the cleaning is done after the variables are selected.

8 regression models were tuned with `GridSearchCV` (5-fold cross-validation) and evaluated on the test set
(200 students, `random_state=42`, so the results are reproducible).

| Model             | RMSE (test) | MAE  | R² (test) | RMSE (cross-validation) |
|-------------------|-------------|------|-----------|-------------------------|
| Lasso             | 7.31        | 5.93 | 0.79      | 7.34                    |
| Ridge             | 7.32        | 5.95 | 0.79      | 7.34                    |
| **Linear Regression** | **7.32** | **5.95** | **0.79** | **7.34**            |
| SVR               | 7.34        | 5.97 | 0.79      | 7.34                    |
| Gradient Boosting | 7.52        | 6.09 | 0.78      | 7.54                    |
| Random Forest     | 7.74        | 6.25 | 0.77      | 7.86                    |
| KNN               | 8.62        | 6.73 | 0.71      | 8.61                    |
| Decision Tree     | 8.74        | 6.99 | 0.70      | 8.94                    |

The saved model (`models/best_model.pkl`) is **Linear Regression**. The four linear models are the best, on the test set
and in cross-validation; Linear Regression is the simplest of them (no hyperparameters) and its coefficients are easy to
interpret. It predicts the exam score with an average error of about 7 points.

In the model, **study hours** is by far the most important factor (+9.6 points per daily hour), followed by **sleep**
and **mental health**. Social media, Netflix and exercise are not in the model: their (weak) links with the score come
from the exploratory analysis only.
