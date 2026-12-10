# Major Gift Prospect Prediction

Team Members: Kael and Dimitri

## Problem Statement
Higher education advancement offices have large alumni populations but limited time for prospect research. This project will use machine learning to predict whether an alumnus is likely to make a fiscal-year gift of at least $1,000.

## Dataset
Source: https://www.kaggle.com/datasets/michaelpawlus/fundraising-data

Our dataset contains 2,878 alumni records. Out of these, 172 alumni made major gifts, while 2,706 did not. We used this information to train and compare machine learning models to identify potential major-gift donors.

## Goal
The goal is to identify potential major-gift prospects for human review.

## Project Files

- **01_eda.ipynb:** Explores the alumni dataset, checks missing values, and identifies patterns.
- **02_preprocessing.ipynb:** Cleans the data, prepares features, and checks for data leakage.
- **03_modeling.ipynb:** Trains and compares four models, performs cross-validation, analyzes errors, and evaluates the final SVM.
- **models/svm_final.pkl:** Our saved and tested SVM model.
- **data/:** Contains the original and working alumni datasets.

## Results


We compared Logistic Regression, SVM, Random Forest, and Gradient Boosting.

Our baseline achieved 94.01% cross-validation accuracy but failed to identify any major-gift donors.

We selected our tuned SVM based on recall. On the final test set, it achieved 64.71% recall, 10.23% precision, and an F1-score of 0.1767.

The results showed that our model could identify actual major-gift donors, but it also produced many false alarms.
