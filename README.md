# 🎧 Audiobook Churn Prediction using Deep Learning

This project builds a neural network classifier to predict whether a user is likely to stop using an audiobook platform. It leverages user engagement data and applies data preprocessing techniques, model training, and evaluation using TensorFlow.

## 📁 Files

- `mnist.ipynb` – Jupyter notebook containing full preprocessing, model training, and evaluation pipeline.
- `Audiobooks_data.csv` – Dataset of user behavior with churn labels.

## 🚀 Project Highlights

- Cleaned and preprocessed audiobook user data (standardization, balancing, label encoding)
- Split dataset into training (80%), validation (10%), and test (10%) sets
- Built a feedforward neural network with:
  - 2 hidden layers (50 neurons each)
  - ReLU activations and softmax output
- Trained with 100 epochs, batch size of 100, and early stopping (patience = 2)
- Achieved **~90% test accuracy** on churn prediction task

## 🛠️ Tech Stack

- Python
- TensorFlow / Keras
- Pandas
- NumPy
- Jupyter Notebook

## ▶️ How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
