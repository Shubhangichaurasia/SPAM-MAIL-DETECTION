# SPAM-MAIL-DETECTION NAIVES BAYES
📌 Overview
This project implements a Spam Mail Detector using the Gaussian Naive Bayes algorithm. It uses the UCI Spambase Dataset to train a machine learning model that classifies emails as Spam or **Not Spam **.

The project also includes a custom function that converts raw email text into Spambase-style numerical features, allowing users to test the trained model with their own email messages.

🚀 Features
Load and preprocess the Spambase dataset
Assign meaningful feature names
Split data into training and testing sets
Train a Gaussian Naive Bayes classifier
Predict spam and non-spam emails
Evaluate model performance
Generate a Confusion Matrix
Display Accuracy and Classification Report
Test custom email messages
📂 Dataset
This project uses the Spambase Dataset from the UCI Machine Learning Repository.

Dataset includes:

4,601 email samples
57 input features
1 target column
Binary classification:
0 → Not Spam (Ham)
1 → Spam
🛠️ Technologies Used
Python
Pandas
NumPy
Scikit-learn
Matplotlib
📊 Workflow
Load the Spambase dataset
Read feature names from spambase.names
Assign column names
Split data into training and testing sets
Train a Gaussian Naive Bayes model
Predict test samples
Evaluate accuracy
Generate a classification report
Display the confusion matrix
Predict whether a custom email is spam
🤖 Machine Learning Model
Algorithm: Gaussian Naive Bayes

Evaluation Metrics
Accuracy Score
Precision
Recall
F1-Score
Confusion Matrix
📁 Project Structure
spam-mail-detector/
│── Naive_Bayes.ipynb
│── spambase.data
│── spambase.names
│── README.md
▶️ How to Run
1. Clone the repository
git clone https://github.com/your-username/spam-mail-detector.git
2. Install dependencies
pip install pandas numpy matplotlib scikit-learn
3. Place the dataset files
Download:

spambase.data
spambase.names
and keep them in the project folder.

4. Update the file paths
Replace

data = pd.read_csv(r"C:\Users\aasth\Downloads\spambase\spambase.data")
with

data = pd.read_csv("spambase.data")
Similarly replace

with open(r"C:\Users\aasth\Downloads\spambase\spambase.names")
with

with open("spambase.names")
5. Open the notebook
jupyter notebook
Run all cells.

📈 Output
The notebook generates:

Model Accuracy
Classification Report
Confusion Matrix
Prediction for a custom email
📚 Libraries Used
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

from sklearn.model_selection import train_test_split
from sklearn.naive_bayes import GaussianNB
from sklearn.metrics import (
    accuracy_score,
    confusion_matrix,
    classification_report,
    ConfusionMatrixDisplay
)
🎯 Learning Outcomes
This project demonstrates:

Data preprocessing
Feature engineering
Text classification
Naive Bayes algorithm
Binary classification
Model evaluation
Spam detection using machine learning
