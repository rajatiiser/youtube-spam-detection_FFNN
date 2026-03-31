# YouTube Spam Detection using Feedforward Neural Network (FFNN)

## Project Overview

Online video platforms contain large volumes of user-generated comments, some of which include promotional content, irrelevant advertisements, or misleading links. Automatically detecting such spam comments is an important task in natural language processing and helps improve content quality and user experience.

This project implements a Feedforward Neural Network (FFNN) to classify YouTube comments as spam or non-spam using the YouTube Spam Collection dataset from the UCI Machine Learning Repository. The textual comment data is converted into numerical feature representations using TF-IDF vectorization before being used as input to the neural network classifier.

This repository demonstrates a complete deep learning pipeline including preprocessing, feature extraction, neural network training, and performance evaluation.

---

## Skills Demonstrated

Machine Learning  
Natural Language Processing (NLP)  
Feature Engineering (TF-IDF Vectorization)  
Feedforward Neural Networks (FFNN)  
TensorFlow / Keras  
Data Visualization  
Model Evaluation Techniques  

---

## Dataset Information

Dataset used:

YouTube Spam Collection Dataset  
Source: UCI Machine Learning Repository

The dataset contains labeled YouTube comments categorized as:

Spam (1)  
Non-Spam / Ham (0)

Only the comment text (CONTENT feature) is used as input for model training since it contains semantic information relevant to classification.

Dataset link:

https://archive.ics.uci.edu/ml/datasets/YouTube+Spam+Collection

---

## Project Workflow

The following steps were performed during implementation:

1. Loaded dataset using UCI repository interface
2. Performed exploratory data analysis
3. Checked dataset for missing values
4. Selected relevant input feature (comment text)
5. Converted text into numerical vectors using TF-IDF
6. Split dataset into training and testing sets
7. Designed Feedforward Neural Network architecture
8. Trained model using Adam optimizer
9. Evaluated model using accuracy, precision, recall, and F1-score
10. Visualized performance using confusion matrix and learning curves

---

## Neural Network Architecture

The implemented Feedforward Neural Network consists of:

Input Layer (TF-IDF feature space)

Hidden Layer (128 neurons, ReLU activation)

Hidden Layer (64 neurons, ReLU activation)

Dropout layers for regularization

Output Layer (Sigmoid activation for binary classification)

Loss Function:
Binary Crossentropy

Optimizer:
Adam

---

## Model Evaluation Metrics

The trained classifier is evaluated using:

Accuracy

Precision

Recall

F1-score

Confusion Matrix

Training vs Validation Loss Curve

Training vs Validation Accuracy Curve

These metrics help analyze both prediction performance and model generalization behavior.

---

## Results

The Feedforward Neural Network successfully learns meaningful patterns from textual comments and classifies spam and non-spam comments with high accuracy. The learning curves indicate stable convergence and controlled overfitting behavior.

This demonstrates that TF-IDF combined with dense neural networks provides an effective baseline approach for text classification tasks.

---

## Example Prediction

Example input:

"Subscribe to my channel now!!!"

Model output:

Spam (High probability)

---

## Technologies Used

Python

TensorFlow / Keras

Scikit-learn

NumPy

Pandas

Matplotlib

Seaborn

Plotly (for interactive visualization)

---

## Repository Structure
youtube-spam-detection-ffnn/
│
├── youtube_spam_ffnn.ipynb
├── README.md
├── requirements.txt


---

## Future Improvements

Possible extensions of this project include:

Using word embeddings instead of TF-IDF

Implementing LSTM or GRU architectures

Hyperparameter tuning

Deploying the classifier as a web application

Applying transformer-based models such as BERT

---

## Author

Rajat Kumar

This project is part of my machine learning portfolio demonstrating neural network-based text classification using real-world datasets.
