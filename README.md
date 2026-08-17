Overview
This project implements an AI-driven threat hunting system for real-time Security Operations Center (SOC) automation. It leverages machine learning models to detect anomalies and potential security threats in system behavior data.

Features
Data Collection: Loads and processes system activity data (disk operations, process information)

Data Preprocessing: Handles missing values, duplicates, and feature engineering

Feature Engineering: Extracts time-based features and behavioral metrics

Anomaly Detection: Uses Isolation Forest for unsupervised anomaly detection

Multiple ML Models: Implements various classification algorithms for threat detection

Model Comparison: Evaluates models using multiple performance metrics

Models Implemented
Decision Tree

Random Forest

Support Vector Machine (SVM)

XGBoost

Neural Network (MLP)

Dataset
The system processes data with the following features:

Timestamp (ts): Time of the event

Process ID (PID): Process identifier

Disk Operations: RDDSK, WRDSK, WCANCL, DSK

Command (CMD): Executed command

Label: Classification label (0=normal, 1=anomaly)

Type: Categorization of the event

Requirements
Python 3.x

Libraries:

pandas

numpy

scikit-learn

xgboost

matplotlib

seaborn

Installation
bash
# Clone the repository
git clone <repository-url>

# Install dependencies
pip install -r requirements.txt
Usage
Prepare the dataset: Place your dataset in the appropriate location (default: /content/linux_disk_1.csv)

Run the notebook: Execute all cells in the Jupyter notebook sequentially

Results:

Model performance comparison table

Confusion matrices for each model

Best performing model selection

Anomaly detection results from Isolation Forest

Outputs
Feature Importance: Ranking of most significant features

Model Performance: Accuracy, Precision, Recall, and F1-Score

Best Model: Automatically selected based on F1-Score

Visualizations: Confusion matrices saved as confusion_matrices.png

Key Performance Metrics
The models are evaluated using:

Accuracy

Precision

Recall

F1-Score

Confusion Matrix

Notes
The system includes synthetic data generation if the dataset is not found

Feature engineering includes time-based features and behavioral ratios

The model automatically selects the top features based on importance scores

Future Enhancements
Real-time data streaming integration

Enhanced feature extraction

Deep learning models implementation

Automated alert generation

Dashboard visualization for SOC analysts
