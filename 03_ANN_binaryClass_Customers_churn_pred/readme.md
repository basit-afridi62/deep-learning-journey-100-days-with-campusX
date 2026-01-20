# 🧠 Customer Churn Prediction using Artificial Neural Network (ANN)

This notebook demonstrates how an **Artificial Neural Network (ANN)** — also known as a **Multilayer Perceptron (MLP)** — can be used to predict **customer churn**, i.e., whether a customer is likely to leave a company or continue using its services.

---

## 📘 Overview

An **ANN (Artificial Neural Network)** is a computational model inspired by the human brain, made up of layers of interconnected neurons.  
A **Multilayer Perceptron (MLP)** is a specific type of ANN consisting of:
- **Input Layer** — takes the feature inputs (customer attributes)
- **Hidden Layers** — perform transformations using weighted connections and activation functions like **ReLU**
- **Output Layer** — produces the final prediction (e.g., churn or not churn) using a **Sigmoid** activation for binary classification

This notebook builds such an MLP using **TensorFlow/Keras**, showing how a simple feedforward network can classify customer churn based on numerical and categorical data.

---

## ⚙️ Steps in the Notebook

1. **Data Preprocessing**
   - Load and clean customer data
   - Encode categorical columns using label encoding or one-hot encoding
   - Normalize numerical features with `StandardScaler`

2. **Model Creation (ANN / MLP)**
   - Build a sequential neural network with:
     - Input layer (matching number of features)
     - One or more hidden layers with **Dense (fully connected)** neurons using **ReLU** activation
     - Output layer with **Sigmoid** activation for binary output (churn vs. not churn)

3. **Compilation & Training**
   - Loss function: `binary_crossentropy`
   - Optimizer: `adam`
   - Metric: `accuracy`
   - Model trained for several epochs to minimize loss and improve accuracy

4. **Evaluation**
   - Accuracy and loss curves visualized after training
   - Confusion matrix and classification report used for performance analysis
   - Key metrics like **precision**, **recall**, and **F1-score** are displayed

---

## 🧠 Understanding the Model

- Each **neuron** receives weighted inputs, applies an **activation function**, and passes output to the next layer.  
- **Hidden layers** learn complex relationships that simple linear models (like logistic regression) cannot capture.  
- By adjusting **weights** during training, the network minimizes the error between predicted and actual values.  
- The final output neuron gives a probability (0 to 1) representing the chance of churn.

---

## 📸 Output Visualization

Below is the output visualization of the trained ANN model (accuracy/loss plots and confusion matrix):

![ANN accuracy and loss](Capture.PNG)

---

## 💡 Key Takeaways

- An **ANN** is essentially a **Multilayer Perceptron**, where multiple layers of neurons enable the model to learn **non-linear** and **complex patterns**.  
- This structure makes it much more powerful than a single perceptron, which can only handle linearly separable data.  
- Customer churn prediction benefits from MLPs because churn behavior often depends on **multiple interacting factors** (e.g., balance, tenure, activity).

---

**Author:** Abdul Basit  
**Topic:** Customer Churn Prediction using Artificial Neural Network (ANN)  
**Tools:** Python · TensorFlow · Keras · Pandas · NumPy · scikit-learn · Matplotlib · Seaborn
