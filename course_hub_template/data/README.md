# Data folder

This folder contains small **demo datasets** for teaching purposes.

## iris.csv
- Classic Iris dataset (150 rows)
- Columns: sepal/petal measurements + `target` + `species`
- Use it for Week 01–02 EDA and simple baseline classification.

> For larger datasets, we will provide download links and you should NOT commit large files to your assignment repo.

# colab 에서 mport 할때 
 from sklearn.datasets import load_iris
import pandas as pd

iris = load_iris(as_frame=True)
df = iris.frame.copy()
df["species"] = df["target"].map(dict(enumerate(iris.target_names)))
df = df.drop(columns=["target"])
df.head()
