# ⚡ Support Vector Machine (SVM) Machine Learning Projects

This repository contains two end-to-end Machine Learning projects implemented using **Support Vector Machine (SVM)** algorithms. The projects demonstrate both **classification** and **regression** tasks while following the complete Machine Learning pipeline, including data preprocessing, exploratory data analysis (EDA), model training, evaluation, and hyperparameter tuning.

---

# 🚀 Projects Included

## 1. Iris Flower Classification (SVM Classifier)

A multiclass classification model that predicts the species of an Iris flower based on its physical characteristics such as sepal length, sepal width, petal length, and petal width.

### Objective

Classify Iris flowers into one of three species:

* Iris Setosa
* Iris Versicolor
* Iris Virginica

using Support Vector Machine Classification.

---

## 2. Diabetes Progression Prediction (SVM Regressor)

A regression model that predicts diabetes progression based on patient clinical measurements and medical attributes.

### Objective

Estimate diabetes progression using Support Vector Regression (SVR) and evaluate the model's predictive performance.

---

# 📂 Repository Structure

```text
SVM-Projects/
│
├── Iris_Classification/
│   ├── Iris_SVM_Classifier.ipynb
│   ├── iris.csv
│   └── README.md
│
├── Diabetes_Prediction/
│   ├── Diabetes_SVM_Regressor.ipynb
│   ├── diabetes.csv
│   └── README.md
│
└── requirements.txt
```

---

# 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

# 📌 Machine Learning Workflow

Both projects follow a structured Machine Learning pipeline.

## 1. Data Collection

* Load datasets
* Understand feature descriptions
* Explore dataset structure
* Identify input and target variables

---

## 2. Data Cleaning

* Handle missing values
* Remove duplicate records
* Verify data types
* Correct inconsistent values

---

## 3. Exploratory Data Analysis (EDA)

Performed extensive exploratory analysis using:

* Histograms
* Box Plots
* Scatter Plots
* Pair Plots
* Count Plots
* Distribution Plots
* Correlation Heatmaps
* Feature Relationship Analysis
* Outlier Detection

---

## 4. Data Preprocessing

* Label Encoding (where required)
* Feature Scaling using StandardScaler
* Feature Selection
* Train-Test Split

> **Note:** Feature scaling is essential for Support Vector Machines since they rely on distance calculations and optimization.

---

# 🌸 Project 1: SVM Classifier (Iris Dataset)

## Model Training

Implemented **Support Vector Classifier (SVC)** using Scikit-learn.

Training process includes:

* Training the SVM classifier
* Predicting Iris species
* Comparing predicted and actual labels

---

### Evaluation Metrics

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix
* Classification Report

---

### Model Performance Improvement

Several optimization techniques were applied to improve classification performance:

* Feature Scaling
* Feature Selection
* Kernel Comparison (Linear, Polynomial, RBF)
* Hyperparameter Tuning (`C`, `gamma`, `kernel`)
* Cross Validation
* Comparing model performance across different kernels

---

# 📈 Project 2: SVM Regressor (Diabetes Dataset)

## Model Training

Implemented **Support Vector Regression (SVR)** using Scikit-learn.

Training process includes:

* Training the regression model
* Predicting diabetes progression
* Comparing actual and predicted values

---

### Evaluation Metrics

* R² Score
* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)

---

### Model Performance Improvement

Performance optimization techniques include:

* Feature Scaling
* Feature Engineering
* Feature Selection
* Hyperparameter Tuning (`C`, `epsilon`, `gamma`)
* Kernel Comparison
* Cross Validation
* Comparing performance before and after optimization

---

# 📊 Results

The Support Vector Machine models demonstrate strong predictive performance for both classification and regression tasks.

For the **Iris Classification** project, evaluation focused on:

* Accuracy
* Precision
* Recall
* F1-Score

For the **Diabetes Regression** project, evaluation focused on:

* R² Score
* MAE
* RMSE
* MSE

Model performance improved through careful preprocessing and hyperparameter tuning.

---

# 📚 Learning Outcomes

These projects demonstrate practical implementation of:

* Support Vector Classification (SVC)
* Support Vector Regression (SVR)
* Exploratory Data Analysis (EDA)
* Data Cleaning
* Feature Engineering
* Feature Scaling
* Feature Selection
* Kernel Functions
* Hyperparameter Tuning
* Classification Metrics
* Regression Metrics
* Cross Validation
* Scikit-learn Implementation

---

# ▶️ Installation

Clone the repository:

```bash
git clone https://github.com/poojasabbani/SVM.git
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Run either notebook to explore the implementation.

---

# 📦 Requirements

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

# 🎯 Future Improvements

* GridSearchCV for Hyperparameter Optimization
* Compare Multiple Kernel Functions
* Ensemble Learning Methods
* Model Deployment using Streamlit or Flask
* Real-time Prediction API
* Compare with KNN, Decision Tree, Random Forest, Logistic Regression, and XGBoost

---

# 🤝 Contributions

Contributions, suggestions, and improvements are welcome. Feel free to fork this repository and submit a pull request.

---

# 📄 License

This project is licensed under the MIT License.

---

⭐ If you found this project helpful, consider giving the repository a star on GitHub!
