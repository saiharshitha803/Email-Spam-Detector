# Email-Spam-Detector
>> Overview
Email spam is a common problem that can clutter inboxes and cause security risks. This project builds a simple yet effective model to classify emails as Spam or Ham.

The workflow includes:
Cleaning the data
Converting emails into numerical features using TF-IDF Vectorizer
Training a Logistic Regression classifier
Testing predictions on new emails

>> Dataset
Source: Kaggle
 (sample mail dataset)
Columns:
Message → Text content of the email
Category → Label (spam or ham)
Label Encoding:
spam → 0
ham → 1

>>Model Details
Feature Extraction: TF-IDF vectorization of email messages
Classifier: Logistic Regression
Train-Test Split: 80% training, 20% testing

>>Technologies Used
Python 3.x
Libraries: pandas, numpy, scikit-learn
Jupyter Notebook / Google Colab

>>Installation
Clone this repository:
git clone https://github.com/ysaiharshitha803/Email-Spam-Detector.git
cd Email-Spam-Detector

>>>.>>>Results

Training Accuracy: 96%
Test Accuracy: 96%

