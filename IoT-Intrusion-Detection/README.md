
# IoT Network Intrusion Detection

Machine Learning project for network traffic
classification and IoT intrusion detection.

## Dataset
CICIDS2017

## Objectives
- Classify benign and malicious network traffic
- Compare Decision Tree, KNN, SVM,
  Random Forest and XGBoost
- Explore network traffic using K-Means
- Build a demonstration application

## Data Exploration and Preprocessing

This part of the project focuses on the exploration, cleaning and validation of the CICIDS2017 dataset.

### Work completed
- Exploration of MachineLearningCSV and TrafficLabelling.
- Analysis of data quality and structure.
- Treatment of infinite and invalid values.
- Removal of empty rows, constant features and redundant columns.
- Analysis of missing values, duplicates and class distributions.
- Validation of the cleaned datasets.

### Results
- 2,830,743 observations retained per dataset version.
- 68 features in MachineLearningCSV.
- 70 features in TrafficLabelling.
- Missing values retained for appropriate preprocessing in machine learning pipelines.
- Duplicate observations retained to avoid losing potentially distinct network flows.

### Project resources
- Cleaned Data: cleaned datasets, figures and cleaning summary.
- Notebooks: exploration notebooks.
- Scripts: Python scripts.
- Data_Explo_and_Clean.pdf: detailed preprocessing report.

### Technologies
Python, Pandas, NumPy, Matplotlib, Seaborn and Jupyter Notebook.

