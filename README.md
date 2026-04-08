# Tensor-Board
# 📊 Deep Learning Visualization with TensorBoard

Building a Neural Network is only half the battle; understanding how it learns is the other half. This repository demonstrates how to integrate **TensorBoard** into a **TensorFlow/Keras** workflow to monitor training progress, visualize model graphs, and debug performance.

---

## 🛠️ The Visualization Stack
* **Deep Learning:** TensorFlow & Keras
* **Monitoring:** TensorBoard
* **Environment:** Jupyter Notebook / Google Colab
* **Dataset:** MNIST (Handwritten Digits)

---

## 🧠 Key Concepts Implemented

### 1. The Callbacks Mechanism
Implemented `tf.keras.callbacks.TensorBoard` to automatically log data during the training process. This allows for:
* **Scalars:** Tracking loss and accuracy metrics over every epoch.
* **Graphs:** Visualizing the structure of the Neural Network layers.
* **Histograms:** Examining how weights and biases change over time.

### 2. Log Management
* Created a systematic directory structure (`logs/`) to store event files.
* Used dynamic log naming (e.g., using timestamps) to compare different training runs (e.g., comparing different learning rates or hidden layer sizes).

### 3. Interactive Dashboard
* Demonstrated how to launch the TensorBoard server directly within a notebook using:
  ```python
  %load_ext tensorboard
  %tensorboard --logdir logs/

🚀 How to Run
1. **Clone the repository:**
git clone [https://github.com/Manaswi9123/Python-DataScience-Fundamentals.git](https://github.com/Manaswi9123/Python-DataScience-Fundamentals.git)

2. **Install Dependencies:**
pip install tensorflow tensorboard numpy matplotlib

3. **Execute:** Open TensorBorad.ipynb and run the cells.

4. **Launch Dashboard:** The final cell will open the interactive TensorBoard interface inside the notebook.
