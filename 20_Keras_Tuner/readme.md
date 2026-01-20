# 🧠 Hyperparameter Tuning with Keras Tuner

This project demonstrates how to **optimize neural network performance** using **Keras Tuner**, a library for automating hyperparameter search in deep learning models.

---

## 🚀 Overview
Instead of manually guessing parameters like the optimizer type, number of layers, or number of neurons, **Keras Tuner** helps automatically find the best combination of hyperparameters that yield the highest validation accuracy.

🔗 **Official Documentation:** [Keras Tuner Getting Started](https://keras.io/keras_tuner/getting_started/)

---

## 🧩 Step-by-Step Explanation

### 1️⃣ Objective
We aim to tune multiple hyperparameters:
- The **optimizer** used for training  
- The **number of layers**  
- The **number of neurons** in each layer  
- The **activation functions**

Each of these affects model convergence, speed, and performance — so tuning them can make a huge difference.

---

### 2️⃣ Base Model Setup
We define a simple **Sequential** model with:
- Input layer → `Dense(32, activation='relu', input_dim=8)`  
- Output layer → `Dense(1, activation='sigmoid')`

```python
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense
import keras_tuner as kt

def build_model(hp):
    model = Sequential()
    model.add(Dense(32, activation='relu', input_dim=8))
    model.add(Dense(1, activation='sigmoid'))
    optimizers = hp.Choice('optimizer', values=['adam', 'sgd', 'rmsprop', 'adadelta'])
    model.compile(optimizer=optimizers, loss='binary_crossentropy', metrics=['accuracy'])
    return model
3️⃣ Random Search with Keras Tuner
We use RandomSearch to try different combinations of hyperparameters:

python
Copy code
tuner = kt.RandomSearch(
    hypermodel=build_model,
    objective="val_accuracy",
    max_trials=3
)

tuner.search(X_train, y_train, epochs=2, validation_data=(X_test, y_test))
tuner.results_summary()
📊 Here’s what happens:

objective="val_accuracy" → Keras Tuner tries to maximize validation accuracy

max_trials=3 → Tries three different hyperparameter sets

tuner.results_summary() → Displays the best-performing configuration

4️⃣ Expanding the Search
You can further tune more parameters:

python
Copy code
hp_units = hp.Int('units', min_value=16, max_value=128, step=16)
hp_activation = hp.Choice('activation', values=['relu', 'tanh', 'sigmoid'])
This lets you find the best number of neurons, layers, activation functions, and even learning rates for your model.

⚙️ Benefits of Using Keras Tuner
✅ Automates hyperparameter search and saves time
✅ Works seamlessly with TensorFlow/Keras models
✅ Supports RandomSearch, Hyperband, and Bayesian Optimization
✅ Gives detailed summaries for every trial

📘 Summary
Step	Task	Description
1	Define build_model()	Create a tunable model architecture
2	Configure tuner	Select tuner type and objective metric
3	Run search	Explore multiple hyperparameter combinations
4	Analyze results	Retrieve the best configuration and retrain

🔍 Further Reading
👉 Keras Tuner Official Documentation

🧩 In Short
This notebook shows how to automatically choose the best optimizer, activation function, number of layers, and neurons using Keras Tuner — allowing you to build an optimal neural network architecture without tedious manual trial and error.