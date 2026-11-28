# Deploying Web-Based Machine Learning Models

## Part 1 · Machine learning foundations

Start with the course introduction, then follow the lessons in order. Each lesson links to the slides and any accompanying practice materials.

| Lesson | Topic | Practice |
| --- | --- | --- |
| 01 | [Course introduction](01-introduction/) | Course overview |
| 02 | [Data preparation and descriptive statistics](02-data-preparation/) | Dairy preprocessing and tour feature selection |
| 03 | [Regression](03-regression/) | Bakery regression and tour price prediction |
| 04 | [Classification with logistic regression](04-logistic-regression/) | Iris, breast cancer classification, and an ROC threshold simulator |
| 05 | [Instance-based learning](05-instance-based-learning/) | E-commerce recommendations |
| 06 | [Decision trees](06-decision-trees/) | Lecture slides |
| 07 | [Ensemble learning](07-ensemble-learning/) | Lecture slides |

## Download and run

Choose **Code → Download ZIP** on GitHub and extract the archive, or clone it with Git. Open a lesson’s PDF to read the slides or its PowerPoint to download the editable deck.

For the Python labs, install the notebook packages in your Python environment and launch JupyterLab from the extracted course folder.

```bash
python -m pip install jupyterlab pandas numpy matplotlib scikit-learn openpyxl joblib
python -m jupyterlab
```

The tour price regression notebook uses the older `squared=False` option for RMSE. For that lab, use a separate Python 3.11 environment and install `python -m pip install "scikit-learn==1.5.2" xgboost catboost` in addition to the notebook packages above. Open each notebook in its own lab directory so its relative dataset paths resolve.
