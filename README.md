# 🌸 Machine Learning Fundamentals
### Iris Flower Classification using Python & Scikit-learn

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Scikit--learn-Machine%20Learning-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?style=for-the-badge&logo=numpy&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Platform-Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white" />
  <img src="https://img.shields.io/badge/Project-Machine%20Learning-6A5ACD?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Level-Beginner-2E8B57?style=for-the-badge" />
</p>

---

## 🚀 Project Overview

This project demonstrates the fundamentals of Machine Learning through an end-to-end Iris Flower Classification system.

Using the popular Iris dataset and Scikit-learn, a Decision Tree Classifier is trained to identify flower species based on their physical measurements.

The project covers dataset exploration, feature selection, model training, testing, evaluation, and predictions on new flower measurements.

**Development Environment:** Google Colab

## 🎯 Project Objectives

- Understand the basic Machine Learning workflow.
- Explore a beginner-friendly classification dataset.
- Train a Machine Learning model using Scikit-learn.
- Split data into training and testing sets.
- Evaluate model performance using accuracy and classification metrics.
- Test the trained model with new input data.
- Understand actual versus predicted results.

## 🌺 Meet the Iris Flower Species

The Iris dataset contains three flower classes:

### 1. Iris Setosa

![Iris Setosa](https://commons.wikimedia.org/wiki/Special:FilePath/Wild%20iris%20flower%20iris%20setosa.jpg?width=500)

### 2. Iris Versicolor

![Iris Versicolor](https://commons.wikimedia.org/wiki/Special:FilePath/Iris%20versicolor.jpg?width=500)

### 3. Iris Virginica

![Iris Virginica](https://commons.wikimedia.org/wiki/Special:FilePath/Iris%20virginica.jpg?width=500)

*Note: These are representative botanical photographs of the three species. They are not photographs of individual samples in the Scikit-learn dataset.*

## 🧰 Tech Stack & Tools

| Technology | Purpose |
|---|---|
| 🐍 Python | Core programming language |
| 🤖 Scikit-learn | Machine Learning model and evaluation |
| 🐼 Pandas | Dataset exploration and manipulation |
| 🔢 NumPy | Numerical computing |
| 📊 Matplotlib | Data visualization |
| ☁️ Google Colab | Cloud-based development environment |
| 📓 Jupyter Notebook | Interactive coding and documentation |
| 🔗 GitHub | Version control and project hosting |

## 📂 Project Structure

```text
machine-learning-fundamentals/
│
├── Machine_Learning_Fundamentals_Iris_Classification.ipynb
│
└── README.md
```

## ⚙️ Machine Learning Workflow

### 01. Import Libraries
Imported the required Python libraries and Scikit-learn modules.

### 02. Dataset Loading
Loaded the Iris dataset using Scikit-learn's built-in dataset utility.

### 03. Data Exploration
Explored the dataset using:
- Dataset shape
- Feature names
- Statistical summary
- Species distribution
- Dataset information

### 04. Data Visualization
Created a bar chart to understand the distribution of the three Iris flower species.

### 05. Train-Test Split
Divided the dataset into:
- 80% Training Data
- 20% Testing Data

Used a fixed random state and stratified splitting for reproducibility and class balance.

### 06. Model Training
Trained a **Decision Tree Classifier** using the training dataset.

### 07. Model Evaluation
Evaluated the model using:
- Accuracy Score
- Precision
- Recall
- F1-Score
- Classification Report
- Confusion Matrix

### 08. Prediction
Provided new flower measurements to the trained model and predicted the corresponding Iris species.

## 🧠 Machine Learning Model

**Algorithm:** Decision Tree Classifier

The model learns patterns from the training data and uses those patterns to classify an Iris flower into one of three categories:

- Iris Setosa
- Iris Versicolor
- Iris Virginica

## 💻 Code Preview

```python
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeClassifier
from sklearn.metrics import accuracy_score

# Load dataset
iris = load_iris()

X = iris.data
y = iris.target

# Split dataset
X_train, X_test, y_train, y_test = train_test_split(
    X, y,
    test_size=0.2,
    random_state=42,
    stratify=y
)

# Train model
model = DecisionTreeClassifier(random_state=42)
model.fit(X_train, y_train)

# Make predictions
y_pred = model.predict(X_test)

# Evaluate model
accuracy = accuracy_score(y_test, y_pred)

print("Model Accuracy:", accuracy * 100, "%")
```

## 📊 Model Evaluation & Results

The model's performance is evaluated on unseen testing data.

| Evaluation Metric | Description |
|---|---|
| Accuracy | Overall correct predictions |
| Precision | Correct positive predictions |
| Recall | Ability to identify actual classes |
| F1-Score | Balance between precision and recall |
| Confusion Matrix | Actual versus predicted classes |

**Actual model accuracy and evaluation results are available in the executed Google Colab notebook.**

## 🔮 Future Enhancements

- Experiment with Logistic Regression and Random Forest.
- Compare different classification algorithms.
- Improve model evaluation and visualization.
- Add interactive flower predictions.
- Develop a simple web application for real-time classification.

## ▶️ How to Run the Project

### Option 1 — Google Colab

1. Open the notebook in Google Colab.
2. Run the cells sequentially.
3. Review dataset exploration and visualizations.
4. Train and evaluate the model.
5. Test new flower predictions.

### Option 2 — Run Locally

Clone the repository:

```bash
git clone https://github.com/ayushi857-dev/machine-learning-fundamentals.git
cd machine-learning-fundamentals
```

Install dependencies:

```bash
pip install pandas numpy matplotlib scikit-learn
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

## 📚 Key Learning Outcomes

- Understanding the Machine Learning lifecycle.
- Working with built-in Scikit-learn datasets.
- Understanding features and target labels.
- Splitting data into training and testing sets.
- Training a classification model.
- Evaluating predictions using classification metrics.
- Making predictions using new input measurements.

## 👩‍💻 Author

### Ayushi Shukla

**Aspiring AI/ML Engineer | Python | Data Analytics | Machine Learning**

[![GitHub](https://img.shields.io/badge/GitHub-ayushi857--dev-181717?style=for-the-badge&logo=github)](https://github.com/ayushi857-dev)

---

<p align="center">
  <b>Learn • Experiment • Train • Predict</b>
</p>

<p align="center">
  Building practical Machine Learning skills through hands-on projects.
</p>
