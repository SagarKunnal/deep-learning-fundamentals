# 🧠 Deep Learning Fundamentals & Neural Network Labs

A beginner-to-intermediate collection of Jupyter Notebooks demonstrating core **Deep Learning** and **Machine Learning** concepts using **TensorFlow/Keras**, **Scikit-Learn**, **Pandas**, and **Seaborn**.

---

## 📂 Repository Structure

```text
.
├── Basic.ipynb             # Binary classification ANN, Data scaling & Batch/SGD optimizers
├── Iris_prediction.ipynb   # EDA, Scikit-Learn Perceptron vs. Keras ANN Multi-class classification
└── README.md
```

---

## 📖 Notebook Summaries

### 1. `Basic.ipynb` — Artificial Neural Network (ANN) Basics
* **Objective:** Understand how an ANN learns binary decision boundaries from tabular data.
* **Tech Stack:** `TensorFlow`, `Keras`, `Pandas`, `NumPy`, `Scikit-Learn`
* **Key Features:**
  * Data Normalization using Min-Max scaling.
  * Building a Keras `Sequential` model (`Dense` layers with ReLU and Sigmoid activations).
  * Binary Cross-Entropy loss & Model Evaluation.
  * Comparative study of Full Batch, Mini-batch, and Stochastic Gradient Descent (SGD) training dynamics.

### 2. `Iris_prediction.ipynb` — Multi-Class Classification & EDA
* **Objective:** Predict flower species using classic ML baseline vs. a Keras Deep Neural Network.
* **Tech Stack:** `TensorFlow/Keras`, `Scikit-Learn`, `Seaborn`, `Matplotlib`
* **Key Features:**
  * Exploratory Data Analysis (EDA) using pairplots.
  * Preprocessing with `StandardScaler` and One-Hot Encoding (`to_categorical`).
  * Baseline classification with Scikit-Learn's `Perceptron`.
  * Deep Neural Network with `Softmax` output for multi-class classification.
  * Model evaluation via Confusion Matrix, Classification Report, and Training History Plots.

---

## ⚙️ Prerequisites & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/SagarKunnal/deep-learning-fundamentals.git
   cd deep-learning-fundamentals
   ```

2. **Install required dependencies:**
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn tensorflow jupyter
   ```

3. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```

---

## 🛠️ Built With
* [Python 3.x](https://www.python.org/)
* [TensorFlow / Keras](https://www.tensorflow.org/)
* [Scikit-Learn](https://scikit-learn.org/)
* [Pandas](https://pandas.pydata.org/) & [NumPy](https://numpy.org/)
* [Matplotlib](https://matplotlib.org/) & [Seaborn](https://seaborn.pydata.org/)
