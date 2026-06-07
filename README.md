# Iris Flower Classification with Scikit-Learn

## Overview

This project demonstrates a complete machine learning workflow using Python, Jupyter Notebook, and Scikit-Learn.

The project uses the famous Iris dataset to train a machine learning model capable of classifying iris flowers into one of three species:

* Setosa
* Versicolor
* Virginica

The trained model is then saved to disk for later use.

---

## Technologies Used

* Python 3.12
* Jupyter Notebook
* Scikit-Learn
* Joblib

---

## Project Structure

```text
iris-classifier/
├── .venv/
├── iris.ipynb
├── iris_model.pkl
├── screenshots/
└── README.md
```

---

## Understanding the Dataset

The Iris dataset contains measurements collected from iris flowers.

Each flower has four features:

1. Sepal Length
2. Sepal Width
3. Petal Length
4. Petal Width

The dataset contains 150 flower samples.

When running:

```python
print(iris.data.shape)
```

the output is:

```text
(150, 4)
```

This means:

* 150 rows (flower samples)
* 4 columns (measurements)

You can think of the dataset as a spreadsheet:

| Flower | Sepal Length | Sepal Width | Petal Length | Petal Width |
| ------ | ------------ | ----------- | ------------ | ----------- |
| 1      | ...          | ...         | ...          | ...         |
| 2      | ...          | ...         | ...          | ...         |
| ...    | ...          | ...         | ...          | ...         |
| 150    | ...          | ...         | ...          | ...         |

---

## Viewing the Data

The first five flowers can be displayed using:

```python
print(iris.data[:5])
```

This allows inspection of the raw measurements used for training.

---

## Training the Model

A Random Forest Classifier is used for training.

```python
from sklearn.ensemble import RandomForestClassifier

model = RandomForestClassifier()

model.fit(
    iris.data,
    iris.target
)
```

During training, the model learns the relationship between flower measurements and their species labels.

---

## Making Predictions

After training, the model can predict the species of a flower.

```python
model.predict([iris.data[0]])
```

The prediction returns a numeric label:

```text
0 = setosa
1 = versicolor
2 = virginica
```

The available class names can be displayed using:

```python
print(iris.target_names)
```

Output:

```text
['setosa' 'versicolor' 'virginica']
```

---

## Saving the Model

The trained model is saved using Joblib.

```python
import joblib

joblib.dump(
    model,
    "iris_model.pkl"
)
```

This creates a reusable model file that can be loaded later without retraining.

---

## How to Run

### Activate the Virtual Environment

```bash
source .venv/bin/activate
```

### Launch Jupyter

```bash
jupyter notebook
```

### Open the Notebook

Run all notebook cells in order to:

1. Load the dataset
2. Explore the data
3. Train the model
4. Make predictions
5. Save the trained model

---

## Screenshots

### Dataset Shape
![Dataset Shape](screenshots/dataset-shape.png)

### Model 
![Random_forest_model](screenshots/iris_random_forest_model.png)

### Dataset Features and Classes
![Features and Classes](screenshots/features-and-classes.png)

### Model Prediction
![Model Prediction](screenshots/model-prediction.png)

### Saved Model File
![Saved Model](screenshots/saved-model.png)


## Learning Outcomes

This project demonstrates:

* Working with Python virtual environments
* Using Jupyter Notebooks
* Loading datasets with Scikit-Learn
* Training a machine learning model
* Making predictions
* Saving trained models for reuse

These concepts form the foundation for more advanced Machine Learning, MLOps, Kubernetes, and OpenShift AI workflows.
