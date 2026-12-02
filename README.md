# 🤖 AI AutoML Analyzer

### Automated Machine Learning Analysis Platform

AI AutoML Analyzer is a web-based machine learning platform built using Python and Streamlit. It allows users to upload datasets, perform data preparation, train multiple machine learning algorithms, compare their performance, and automatically identify the best-performing model.

The platform supports Classification, Regression, and Clustering tasks, making machine learning analysis easier without requiring users to manually write model-training code.

## 🚀 Live Demo

[Try AI AutoML Analyzer](# 🤖 AI AutoML Analyzer

### Automated Machine Learning Analysis Platform

AI AutoML Analyzer is a web-based machine learning platform built using Python and Streamlit. It allows users to upload datasets, perform data preparation, train multiple machine learning algorithms, compare their performance, and automatically identify the best-performing model.

The platform supports Classification, Regression, and Clustering tasks, making machine learning analysis easier without requiring users to manually write model-training code.

## 🚀 Live Demo

[Try AI AutoML Analyzer](https://automl-and-data-analyzer-6lfgzrrwukhp7hsp65vyzd.streamlit.app/)

## ✨ Key Features

- **Multiple File Format Support:** Upload datasets in CSV, XLSX, XLS, and DOCX formats. Word documents are supported when they contain tabular datasets.
- **Data Preparation:** Preview datasets and remove multiple unnecessary columns before analysis.
- **Automatic Problem Handling:** Supports Classification, Regression, and Clustering.
- **Multiple Algorithm Training:** Automatically trains and evaluates multiple machine learning algorithms.
- **Best Model Selection:** Compares model performance and identifies the best-performing algorithm.
- **Model Comparison:** Displays individual algorithm scores for easy comparison.
- **Automated Insights:** Generates insights based on model performance and dataset analysis.
- **Data Visualization:** Generates graphs and visualizations based on the processed dataset.
- **Pipeline Logs:** Provides information about the analysis process.
- **Admin Panel:** Password-protected admin access.
- **Analysis History:** Stores previous analysis results using SQLite.

## 🧠 Machine Learning Algorithms

The platform supports three major machine learning categories.

### 1. Classification
Used for predicting categorical outcomes.

Algorithms:
- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- Support Vector Machine (SVM)

Evaluation Metric: Accuracy Score

### 2. Regression
Used for predicting continuous numerical values.

Algorithms:
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Support Vector Regressor (SVR)

Evaluation Metric: R² Score

### 3. Clustering
Used for discovering patterns and grouping similar data points without requiring a target variable.

Algorithms:
- K-Means
- DBSCAN
- Agglomerative Clustering (Hierarchical)

Evaluation Metric: Silhouette Score

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Web application interface |
| Pandas | Data manipulation and preprocessing |
| NumPy | Numerical operations |
| Scikit-learn | Machine learning algorithms |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SQLite | Analysis history storage |
| Python-docx | Reading tables from Word documents |
| Git & GitHub | Version control and project hosting |

## 📂 Project Structure

```text
AI-AutoML-Analyzer/
│
├── app.py                 # Main Streamlit application
├── pipe.py                # AutoML pipeline and model training
├── db.py                  # SQLite database operations
├── automl.db              # Local analysis history database
├── requirements.txt       # Project dependencies
├── runtime.txt            # Python runtime configuration
└── README.md              # Project documentation
```

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/Alfaiz55/automl-and-data-analyzer.git
```

### 2. Navigate to the Project Directory

```bash
cd automl-and-data-analyzer
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

For Windows:

```bash
venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Application

```bash
streamlit run app.py
```

The application will open in your default browser.

## 📊 How to Use

1. Open the AI AutoML Analyzer application.
2. Upload a dataset in a supported format.
3. Preview the uploaded dataset.
4. Remove unnecessary columns if required.
5. Select a target variable for Classification or Regression.
6. For Clustering, proceed without selecting a target variable.
7. Start the analysis.
8. View the performance scores of all tested algorithms.
9. Explore the best-performing model, automated insights, and visualizations.
10. Access previous analysis records through the Admin Panel.

## 🎯 Project Objective

The primary objective of this project is to simplify the machine learning workflow by automating repetitive tasks such as data preparation, algorithm training, performance evaluation, and model comparison.

It aims to make machine learning more accessible to users who want to analyze datasets and explore predictive models without manually implementing the entire ML pipeline.

## 🔮 Future Improvements

- Advanced hyperparameter optimization.
- Downloadable trained models.
- Support for additional machine learning algorithms.
- Advanced feature engineering.
- Interactive prediction interface.
- Improved model evaluation and reporting.
- Enhanced mobile application experience.

## 👨‍💻 Developer

**Mohammad Alfej Alam**

- GitHub: [@Alfaiz55](https://github.com/Alfaiz55)

---

⭐ If you find this project useful, consider giving the repository a star!)

## ✨ Key Features

- **Multiple File Format Support:** Upload datasets in CSV, XLSX, XLS, and DOCX formats. Word documents are supported when they contain tabular datasets.
- **Data Preparation:** Preview datasets and remove multiple unnecessary columns before analysis.
- **Automatic Problem Handling:** Supports Classification, Regression, and Clustering.
- **Multiple Algorithm Training:** Automatically trains and evaluates multiple machine learning algorithms.
- **Best Model Selection:** Compares model performance and identifies the best-performing algorithm.
- **Model Comparison:** Displays individual algorithm scores for easy comparison.
- **Automated Insights:** Generates insights based on model performance and dataset analysis.
- **Data Visualization:** Generates graphs and visualizations based on the processed dataset.
- **Pipeline Logs:** Provides information about the analysis process.
- **Admin Panel:** Password-protected admin access.
- **Analysis History:** Stores previous analysis results using SQLite.

## 🧠 Machine Learning Algorithms

The platform supports three major machine learning categories.

### 1. Classification
Used for predicting categorical outcomes.

Algorithms:
- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- Support Vector Machine (SVM)

Evaluation Metric: Accuracy Score

### 2. Regression
Used for predicting continuous numerical values.

Algorithms:
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Support Vector Regressor (SVR)

Evaluation Metric: R² Score

### 3. Clustering
Used for discovering patterns and grouping similar data points without requiring a target variable.

Algorithms:
- K-Means
- DBSCAN
- Agglomerative Clustering (Hierarchical)

Evaluation Metric: Silhouette Score

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Web application interface |
| Pandas | Data manipulation and preprocessing |
| NumPy | Numerical operations |
| Scikit-learn | Machine learning algorithms |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SQLite | Analysis history storage |
| Python-docx | Reading tables from Word documents |
| Git & GitHub | Version control and project hosting |

## 📂 Project Structure

```text
AI-AutoML-Analyzer/
│
├── app.py                 # Main Streamlit application
├── pipe.py                # AutoML pipeline and model training
├── db.py                  # SQLite database operations
├── automl.db              # Local analysis history database
├── requirements.txt       # Project dependencies
├── runtime.txt            # Python runtime configuration
└── README.md              # Project documentation
```

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/Alfaiz55/automl-and-data-analyzer.git
```

### 2. Navigate to the Project Directory

```bash
cd automl-and-data-analyzer
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

For Windows:

```bash
venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Application

```bash
streamlit run app.py
```

The application will open in your default browser.

## 📊 How to Use

1. Open the AI AutoML Analyzer application.
2. Upload a dataset in a supported format.
3. Preview the uploaded dataset.
4. Remove unnecessary columns if required.
5. Select a target variable for Classification or Regression.
6. For Clustering, proceed without selecting a target variable.
7. Start the analysis.
8. View the performance scores of all tested algorithms.
9. Explore the best-performing model, automated insights, and visualizations.
10. Access previous analysis records through the Admin Panel.

## 🎯 Project Objective

The primary objective of this project is to simplify the machine learning workflow by automating repetitive tasks such as data preparation, algorithm training, performance evaluation, and model comparison.

It aims to make machine learning more accessible to users who want to analyze datasets and explore predictive models without manually implementing the entire ML pipeline.

## 🔮 Future Improvements

- Advanced hyperparameter optimization.
- Downloadable trained models.
- Support for additional machine learning algorithms.
- Advanced feature engineering.
- Interactive prediction interface.
- Improved model evaluation and reporting.
- Enhanced mobile application experience.

## 👨‍💻 Developer

**Mohammad Alfej Alam**

- GitHub: [@Alfaiz55](https://github.com/Alfaiz55)

---

⭐ If you find this project useful, consider giving the repository a star!
