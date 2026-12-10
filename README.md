# MLP_MNIST
Hand written digit classification
# Handwritten Digit Recognition using Multi-Layer Perceptron (MLP)

A deep learning project built with **TensorFlow** and **Keras** to classify handwritten digits (`0–9`) from the **MNIST dataset** using a Multi-Layer Perceptron (MLP) neural network.

---

## 📌 Project Overview

This project walks through an end-to-end image classification workflow in Google Colab:
1. **Data Loading:** Fetches the MNIST dataset (`60,000` training images and `10,000` test images of `28×28` grayscale digits).
2. **Preprocessing:** Normalizes pixel values by scaling them from `[0, 255]` to `[0, 1]`.
3. **Data Visualization:** Plots a `10×10` grid of sample handwritten digits using `Matplotlib`.
4. **Model Architecture:** Builds a Sequential MLP neural network with `Flatten` and `Dense` layers.
5. **Training & Evaluation:** Compiles the model with `Adam` and `sparse_categorical_crossentropy`, trains it with a validation split, evaluates test performance, and plots training vs. validation accuracy and loss curves.

---

## 🛠️ Technologies & Libraries Used

- **Python 3**
- **TensorFlow / Keras** — Model building, training, and dataset loading
- **NumPy** — Array manipulation and normalization
- **Matplotlib** — Visualizing sample digits and training performance metrics
- **Google Colab** — Development environment (T4 GPU runtime)

---

## 🧠 Model Architecture

The neural network uses a **Sequential** architecture:

| Layer | Type | Output Shape | Activation | Description |
| :--- | :--- | :--- | :--- | :--- |
| **Input** | `Flatten` | `(784,)` | — | Converts `28×28` 2D images into a 1D vector |
| **Hidden Layer 1** | `Dense` | `(256,)` | `sigmoid` | Fully connected hidden layer |
| **Hidden Layer 2** | `Dense` | `(128,)` | `sigmoid` | Fully connected hidden layer |
| **Output Layer** | `Dense` | `(10,)` | `sigmoid` | Outputs class scores for digits `0` through `9` |

---

## ⚙️ Training Configuration

- **Optimizer:** `Adam`
- **Loss Function:** `sparse_categorical_crossentropy`
- **Metrics:** `accuracy`
- **Epochs:** `10`
- **Batch Size:** `2000`
- **Validation Split:** `0.2` (20% of training data)

---

## 📂 Project Structure

```text
├── MLP+MNIST.ipynb    # Main Jupyter/Colab notebook with full code and plots
└── README.md          # Project documentation
```

---

## 🚀 How to Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd your-repo-name
   ```

2. **Install dependencies (if running locally):**
   ```bash
   pip install tensorflow numpy matplotlib
   ```

3. **Open the notebook:**
   - Launch Jupyter Notebook / VS Code locally, or upload `MLP+MNIST.ipynb` to **Google Colab**.
   - Run all cells sequentially (`Runtime` -> `Run all`).

---

## 💡 Quick Note on Model Performance
In the current notebook setup:
- Make sure `y_train` is **not** divided by `255` before training (only `X_train` and `X_test` should be normalized by dividing by `255.0`).
- Ensure the training cell (`history = model.fit(...)`) is executed before running `model.evaluate()` and plotting `history.history` so the model learns properly and generates accurate curves.
