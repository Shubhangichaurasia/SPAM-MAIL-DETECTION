# Spam Mail Detection using Naive Bayes

A machine learning project that detects whether an email is **Spam** or **Not Spam (Ham)** using the **Gaussian Naive Bayes** algorithm.

## Overview

This project is built on the **UCI Spambase Dataset** and trains a classifier to predict whether an email message is spam. It also includes a custom function to convert raw email text into Spambase-style numerical features, so you can test the model with your own email content.

## Features

* Loads and preprocesses the Spambase dataset
* Assigns meaningful feature names from `spambase.names`
* Splits data into training and testing sets
* Trains a **Gaussian Naive Bayes** classifier
* Predicts spam and non-spam emails
* Evaluates model performance
* Displays:

  * Accuracy score
  * Classification report
  * Confusion matrix
* Supports testing with custom email messages

## Dataset

This project uses the **Spambase Dataset** from the **UCI Machine Learning Repository**.

Dataset details:

* **4,601** email samples
* **57** input features
* **1** target column
* Binary classification:

  * `0` → Not Spam (Ham)
  * `1` → Spam

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Jupyter Notebook

## Machine Learning Model

**Algorithm Used:** Gaussian Naive Bayes

**Evaluation Metrics:**

* Accuracy Score
* Precision
* Recall
* F1-Score
* Confusion Matrix

## Project Structure

```bash
SPAM-MAIL-DETECTION/
│── Navies Bayes (2).ipynb
│── spambase.data
│── spambase.names
│── README.md
```

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/Shubhangichaurasia/SPAM-MAIL-DETECTION.git
cd SPAM-MAIL-DETECTION
```

### 2. Install dependencies

```bash
pip install pandas numpy matplotlib scikit-learn
```

### 3. Keep dataset files in the project folder

Make sure these files are present in the same directory as the notebook:

* `spambase.data`
* `spambase.names`

### 4. Open the notebook

```bash
jupyter notebook
```

Then open `Navies Bayes (2).ipynb` and run all cells.

## Output

The notebook generates:

* Model accuracy
* Classification report
* Confusion matrix
* Prediction for custom email input

## Example Workflow

1. Load the dataset
2. Read feature names from `spambase.names`
3. Assign column names
4. Split the data
5. Train the Gaussian Naive Bayes model
6. Evaluate predictions
7. Test a custom email message

## Learning Outcomes

This project demonstrates:

* Data preprocessing
* Feature engineering
* Text classification
* Naive Bayes algorithm
* Binary classification
* Model evaluation
* Spam detection using machine learning

## Future Improvements

* Try other classification algorithms like SVM, Logistic Regression, or Random Forest
* Improve feature extraction from raw email text
* Add a web app or Streamlit interface
* Compare model performance across multiple algorithms

## Author

**Shubhangi Chaurasia**
