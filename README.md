# 🌸 Iris Flower Classification Using Support Vector Machine (SVM)

## 📌 Project Overview

This project implements a Machine Learning classification model using the **Support Vector Machine (SVM)** algorithm to predict Iris flower species based on their physical measurements.

The model uses four input features to classify flowers into three different species:

- Setosa
- Versicolor
- Virginica

The project covers the complete Machine Learning workflow, including data exploration, visualization, preprocessing, model training, evaluation, and real-time predictions.

## 🎯 Problem Statement

Identifying flower species based on physical measurements can be challenging when performed manually.

The objective is to develop a supervised Machine Learning classification model that predicts the species of an Iris flower using its sepal and petal measurements.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Pandas | Data manipulation |
| Matplotlib | Data visualization |
| Seaborn | Exploratory Data Analysis |
| Scikit-learn | Machine Learning |
| SVM (SVC) | Classification algorithm |
| StandardScaler | Feature scaling |
| Jupyter Notebook | Development environment |

## 📂 Project Structure

```text
SVM-Iris-Classification/
│
├── SVM_Task.ipynb
│
└── README.md
```

## 📊 Dataset Information

**Dataset:** Iris Dataset (Built-in Scikit-learn Dataset)

The dataset contains 150 observations with four numerical features and three target classes.

### Features

| Feature | Description |
|---|---|
| Sepal Length | Length of the sepal |
| Sepal Width | Width of the sepal |
| Petal Length | Length of the petal |
| Petal Width | Width of the petal |

### Target Classes

- Iris Setosa
- Iris Versicolor
- Iris Virginica

## ⚙️ How It Works

### 1. Importing Libraries
Imported the required Python libraries for data manipulation, visualization, preprocessing, and machine learning.

### 2. Dataset Loading
Loaded the Iris dataset using `sklearn.datasets.load_iris()` and converted it into a Pandas DataFrame.

### 3. Exploratory Data Analysis (EDA)
Performed:
- Dataset inspection using `head()`, `info()`, and `describe()`.
- Dataset shape analysis.
- Missing value identification.
- Flower species distribution analysis.

### 4. Data Visualization
Used:
- Seaborn Pairplot to understand feature relationships and species distribution.
- Correlation Heatmap to analyze relationships between numerical features.

### 5. Train-Test Splitting
Split the dataset into:
- 80% Training Data
- 20% Testing Data

Used stratified sampling to maintain class distribution.

### 6. Feature Scaling
Applied `StandardScaler()` to standardize numerical features before training the SVM model.

### 7. Model Training

Implemented Support Vector Machine using:

```python
model = make_pipeline(
    StandardScaler(),
    SVC(kernel="rbf", C=1)
)

model.fit(X_train, y_train)
```

**Model Configuration:**
- Algorithm: Support Vector Machine
- Classifier: SVC
- Kernel: RBF (Radial Basis Function)
- Regularization Parameter (C): 1

### 8. Model Evaluation

Evaluated the model using:

- Accuracy Score
- Confusion Matrix

```python
pred = model.predict(X_test)

print("Accuracy:", accuracy_score(y_test, pred) * 100)
print(confusion_matrix(y_test, pred))
```

### 9. Real-Time Prediction

Implemented an interactive prediction system that accepts four flower measurements from the user and predicts the corresponding flower species.

Example input:

```text
5.1 3.5 1.4 0.2
```

Example output:

```text
This flower is: setosa
```

## 📈 Model Evaluation

The model performance is evaluated using:

- **Accuracy Score:** Measures the percentage of correctly classified test samples.
- **Confusion Matrix:** Displays the classification results across the three flower species.

The actual accuracy is calculated when the notebook is executed.

## 🌍 Real-World Applications

The machine learning concepts demonstrated in this project can be applied to:

1. Automated plant species classification.
2. Agricultural data analysis.
3. Botanical research.
4. Biological classification systems.
5. Pattern recognition applications.
6. Scientific data analysis.

## 📚 Key Learnings

Through this project, I gained practical experience in:

- Understanding Support Vector Machine algorithms.
- Working with classification problems.
- Performing Exploratory Data Analysis.
- Visualizing data using Matplotlib and Seaborn.
- Understanding feature scaling and StandardScaler.
- Implementing RBF Kernel-based classification.
- Splitting datasets using stratified sampling.
- Evaluating classification models.
- Building interactive real-time prediction systems.

## 🚀 Installation and Execution

### Prerequisites

Make sure Python and Jupyter Notebook are installed.

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Directory

```bash
cd SVM-Iris-Classification
```

### 3. Install Required Libraries

```bash
pip install pandas matplotlib seaborn scikit-learn jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open the Notebook

Open `SVM_Task.ipynb` and execute all cells sequentially.

## 🔮 Future Enhancements

- Compare SVM with Logistic Regression, KNN, and Random Forest.
- Implement hyperparameter tuning using GridSearchCV.
- Add classification reports with precision, recall, and F1-score.
- Develop a web-based prediction interface using Streamlit or Gradio.
- Deploy the trained model as a web application.

## 👨‍💻 Author

**Karthikeyan**

Machine Learning | Python | Data Science

---

⭐ If you find this project useful, consider giving this repository a star!

**#Python #MachineLearning #SVM #SupportVectorMachine #ScikitLearn #DataScience #IrisClassification**
