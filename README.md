# Handwritten Digit Recognition using Artificial Neural Networks (ANN)

## 📌 Project Overview

This project demonstrates the implementation of an **Artificial Neural Network (ANN)** for handwritten digit recognition using the **MNIST Handwritten Digits Dataset**. The model is developed using **TensorFlow/Keras** and is capable of classifying handwritten digits from **0 to 9**. The project includes data preprocessing, ANN model development, model evaluation, performance visualization, and interpretation of results.

---

## 🎯 Objective

The objectives of this project are to:

- Develop an Artificial Neural Network (ANN) for handwritten digit classification.
- Preprocess the MNIST dataset for deep learning.
- Normalize image pixel values.
- Convert target labels into one-hot encoded vectors.
- Train the ANN using TensorFlow/Keras.
- Evaluate model performance using multiple evaluation metrics.
- Visualize training performance using accuracy and loss graphs.

---

## 📂 Dataset

**MNIST Handwritten Digits Dataset**

**Dataset Link:**

https://www.kaggle.com/datasets/oddrationale/mnist-in-csv

> **Note:** The dataset is not included in this repository. Please download it from the Kaggle link above before running the notebook.

---

## 🛠 Libraries Used

- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

---

## 🧠 Model Architecture

The Artificial Neural Network consists of:

- **Input Layer:** 784 neurons (28 × 28 pixels flattened)
- **Hidden Layer 1:** 128 neurons (ReLU Activation)
- **Hidden Layer 2:** 64 neurons (ReLU Activation)
- **Output Layer:** 10 neurons (Softmax Activation)

### Model Configuration

- Optimizer: Adam
- Loss Function: Categorical Crossentropy
- Evaluation Metric: Accuracy
- Epochs: 10
- Batch Size: 32

---

## 🔄 Methodology

1. Load the MNIST handwritten digit dataset.
2. Display sample handwritten digit images.
3. Check for missing values.
4. Separate input features and target labels.
5. Normalize pixel values between 0 and 1.
6. Split the dataset into training and testing sets.
7. Convert target labels into one-hot encoded vectors.
8. Build the ANN model using TensorFlow/Keras.
9. Compile the model with Adam optimizer.
10. Train the model for 10 epochs.
11. Predict handwritten digits on the test dataset.
12. Evaluate the model using accuracy, confusion matrix, and classification report.
13. Plot Accuracy vs Epoch and Loss vs Epoch graphs.

---

## 📊 Evaluation Metrics

The trained ANN model is evaluated using:

- Test Accuracy
- Confusion Matrix
- Classification Report
- Accuracy vs Epoch Graph
- Loss vs Epoch Graph

---

## 📈 Results

- Successfully classified handwritten digits using an Artificial Neural Network.
- Achieved high classification accuracy on the test dataset.
- Training and validation accuracy improved consistently during training.
- Training and validation loss decreased over epochs, indicating effective learning.
- The confusion matrix showed that most handwritten digits were correctly classified, with only a few errors between visually similar digits.

---

## 📝 Conclusion

This project demonstrates the successful implementation of an Artificial Neural Network for handwritten digit recognition using the MNIST dataset. After preprocessing the data and training the ANN with two hidden layers, the model achieved strong classification performance on unseen test images. Hidden layers enabled the network to learn complex patterns from handwritten digits, improving prediction accuracy. Compared with traditional machine learning methods, deep learning automatically learns meaningful feature representations from raw image data, reducing the need for manual feature engineering. However, ANN models generally require more computational resources and longer training times, especially for larger datasets.

---

## 📦 Requirements

```text
tensorflow
numpy
pandas
matplotlib
seaborn
scikit-learn
```

Install the required libraries using:

```bash
pip install -r requirements.txt
```

---

## 📁 Repository Structure

```text
Handwritten-Digit-Recognition-ANN/
│
├── Assignment-8.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 👨‍💻 Author

**Aadya Gupta**

VIT Bhopal University

---

## ⭐ Acknowledgements

- MNIST Handwritten Digits Dataset
- TensorFlow & Keras Documentation
- Scikit-learn Documentation
- Google Colab
- NumPy Documentation
- Matplotlib Documentation
