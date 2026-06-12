# 🌸 Iris Flower Classification Using Artificial Neural Network (ANN)

## 📌 Project Overview

This project implements an Artificial Neural Network (ANN) to classify Iris flowers into three species:

* Setosa
* Versicolor
* Virginica

The model is trained using the Iris dataset from Scikit-Learn and deployed with a simple interactive Gradio frontend in Google Colab.

---

## 🎯 Objective

To build and train an Artificial Neural Network capable of predicting the species of an Iris flower based on its physical measurements.

---

## 📊 Dataset

The Iris dataset contains 150 flower samples with the following features:

* Sepal Length
* Sepal Width
* Petal Length
* Petal Width

Target Classes:

* Setosa
* Versicolor
* Virginica

Dataset Source: Scikit-Learn Built-in Iris Dataset

---

## 🛠️ Technologies Used

* Python
* TensorFlow
* Keras
* NumPy
* Scikit-Learn
* Gradio
* Google Colab

---

## 🧠 ANN Architecture

Input Layer:

* 4 Input Neurons

Hidden Layers:

* Dense Layer (10 Neurons, ReLU)
* Dense Layer (8 Neurons, ReLU)

Output Layer:

* 3 Neurons (Softmax Activation)

Optimizer:

* Adam

Loss Function:

* Sparse Categorical Crossentropy

Evaluation Metric:

* Accuracy

---

## ⚙️ Project Workflow

1. Load Iris Dataset
2. Preprocess Data using StandardScaler
3. Split Data into Training and Testing Sets
4. Build ANN Model using TensorFlow/Keras
5. Train the Model
6. Evaluate Accuracy
7. Make Predictions
8. Create Interactive Frontend using Gradio

---

## 🚀 Features

* ANN-based Flower Classification
* Data Preprocessing and Normalization
* Model Training and Evaluation
* Real-Time Prediction Interface
* User-Friendly Gradio Frontend
* Developed Completely in Google Colab

---

## 📈 Results

The trained ANN model achieves high classification accuracy on the Iris dataset and successfully predicts flower species based on user-provided measurements.

---

## 📷 Frontend

The project includes a Gradio-based web interface where users can enter:

* Sepal Length
* Sepal Width
* Petal Length
* Petal Width

and instantly receive the predicted flower species.

---

## 📚 Learning Outcomes

* Understanding Artificial Neural Networks
* Data Preprocessing Techniques
* Model Training and Evaluation
* TensorFlow and Keras Fundamentals
* Building AI-Powered Interactive Applications
* Integrating Machine Learning Models with Frontend Interfaces
