# Iris Flower Classification — CodeAlpha Task 1

## What this project does
Classifies Iris flowers into three species — Setosa,
Versicolor, and Virginica — using four measurements:
sepal length, sepal width, petal length, petal width.
Three ML models are trained and compared.

## Models used
| Model | Accuracy |
|-------|----------|
| Logistic Regression | ~97% |
| Random Forest | ~97% |
| Support Vector Machine | ~97% |

## Key findings
- Setosa is perfectly separable from the other two species
- Petal length and petal width are the strongest 
  discriminating features (correlation > 0.96)
- All three models achieved above 95% accuracy
- SVM with RBF kernel performs best on unseen data

## Tools used
Python · Pandas · NumPy · Sklearn · Matplotlib · Seaborn

## How to run
pip install pandas numpy scikit-learn matplotlib seaborn
jupyter notebook iris_classification.ipynb
