Income Classification Using Machine Learning

Course: CSE422 – Artificial Intelligence
University: BRAC University
Group: 20

Project Overview

This project focuses on predicting an individual's annual income based on demographic and employment-related information using machine learning techniques.

The project uses the Adult Income (Census Income) dataset to classify individuals into two income categories:

- "<=50K" – Annual income of $50,000 or less.
- ">50K" – Annual income above $50,000.

We implemented different supervised and unsupervised machine learning algorithms to compare their performance and understand how different approaches handle income classification.

Dataset

The Adult Income dataset contains:

- 48,842 instances
- 15 original columns, including the target variable
- Numerical and categorical features

Some of the features include:

- Age
- Workclass
- Education
- Marital Status
- Occupation
- Relationship
- Race
- Sex
- Capital Gain
- Capital Loss
- Hours per Week
- Native Country

Target variable: Income category ("<=50K" or ">50K").

Technologies and Libraries

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

Project Workflow

1. Exploratory Data Analysis (EDA)

We explored the dataset to understand its structure, feature distributions, correlations, and class imbalance.

Visualizations such as histograms, bar charts, and correlation heatmaps were used to understand the data.

2. Data Preprocessing

The following preprocessing techniques were applied:

- Removed the Final Weight column.
- Replaced unknown ("?") categorical values with the mode of their respective columns.
- Applied Label Encoding to the target variable and binary Sex feature.
- Applied One-Hot Encoding to multiclass categorical features.
- Used StandardScaler to standardize numerical features.

After preprocessing, the dataset contained 48,842 rows and 97 columns.

3. Dataset Splitting

The dataset was divided into:

- 80% Training Data
- 20% Testing Data

4. Model Implementation

We implemented three supervised learning algorithms:

Logistic Regression

Used as a baseline classification model to predict income categories.

Gaussian Naive Bayes

Applied a probabilistic classification approach based on Bayes' theorem.

Neural Network (MLP)

Implemented a Multi-Layer Perceptron with two hidden layers containing 64 and 32 neurons, respectively, with a maximum of 1,000 iterations.

We also implemented K-Means Clustering as an unsupervised learning approach to explore natural groupings within the dataset.

Model Performance and Comparison

The models were evaluated using accuracy, precision, recall, confusion matrices, and ROC-AUC scores.

Model| Accuracy| ROC-AUC
Logistic Regression| 85%| 0.90
Neural Network (MLP)| 84%| 0.88
Gaussian Naive Bayes| 55%| 0.78

Key Findings

- Logistic Regression achieved the best overall performance, with 85% accuracy and a ROC-AUC score of 0.90.
- Neural Network (MLP) achieved competitive results with 84% accuracy.
- Gaussian Naive Bayes performed comparatively poorly on this dataset.
- Logistic Regression provided the most balanced overall results among the tested models.

K-Means Clustering

K-Means clustering was also performed to investigate whether individuals could be grouped based on their demographic and employment characteristics.

The clustering results showed that most individuals belonged to one cluster, while a much smaller cluster contained 244 individuals, all belonging to the higher-income category.

This indicated that K-Means did not effectively separate the two income classes.

Conclusion

Through this project, we explored how different machine learning algorithms can be applied to a real-world income classification problem.

The results showed that Logistic Regression performed slightly better than the Neural Network, while Gaussian Naive Bayes struggled with the dataset.

We also observed that class imbalance affected the prediction of the higher-income category. Although the models achieved reasonably good overall accuracy, predicting the minority income class remained a challenge.

Overall, this project helped us understand data preprocessing, exploratory data analysis, supervised learning, unsupervised learning, and model evaluation.

Group Members

- Ashiqul Alam
- Arif Jawad Alvi

Course: CSE422 – Artificial Intelligence
Department of Computer Science and Engineering
BRAC University