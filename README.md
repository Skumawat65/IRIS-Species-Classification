# Iris Species Classification

Predicting the species of an iris flower (setosa, versicolor or virginica) from its sepal and petal measurements.

## Dataset
The classic Iris dataset from scikit-learn (`iris.csv`): 150 flowers, 50 per species, 4 features measured in cm.

## Steps
1. Loaded the data with pandas.
2. Split it into 120 training and 30 test samples (stratified, `random_state=42`).
3. Compared three models using 5-fold cross-validation on the training set.
4. Evaluated the best model on the test set.
5. Plotted petal length against petal width.

## Results

| Model | Cross-validation accuracy |
|---|---|
| Logistic Regression | 95.8% |
| **KNN (k=5)** | **96.7%** |
| Decision Tree | 93.3% |

KNN was selected and reached **93.3% test accuracy** (28 of 30 correct). All setosa and versicolor flowers were identified; 2 virginica flowers were predicted as versicolor.

![Petal length vs petal width](iris_petals.png)

Setosa is clearly separate, while versicolor and virginica overlap slightly.

## Tools
Python, pandas, scikit-learn, Matplotlib, Jupyter Notebook

## How to run
```
pip install pandas scikit-learn matplotlib notebook
jupyter notebook
```
Open the project notebook and run all cells.


**Name** - Shalini Kumawat 
**ID** - CIS921
