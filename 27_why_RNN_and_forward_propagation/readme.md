# 📌 Recurrent Neural Networks (RNN) — Why We Need Them & How They Work

## 🔹 1. Why RNN?  
Traditional neural networks (MLPs, CNNs) treat each input **independently**.  
But many real-world problems require **sequence understanding**, where *previous information matters* — and that’s why we need **RNNs**.

### Examples:
- Predicting the next word in a sentence  
- Machine translation  
- Speech recognition  
- Time-series forecasting (stock price, weather etc.)  
- Video frame prediction  

RNNs bring **memory** to neural networks, letting them handle sequential and time-dependent data.

---

## 🔹 2. What is an RNN?

A **Recurrent Neural Network (RNN)** is a neural network designed for sequential data.  
It processes input step by step, keeping a **hidden state** that carries information from previous time steps — kind of like “memory”.

At each time step:
```
h_t = activation( W_h · h_{t-1} + W_x · x_t + b )
y_t = W_y · h_t + c
```
Where `h_t` is the hidden state at time *t*, `x_t` is input at time *t*, and `y_t` is the output at time *t*.

This looping structure gives RNNs the ability to remember past inputs and use them in predictions.

---

## 🔹 3. Why Not Use a Regular Neural Network?

A regular NN:
- Requires fixed-size input  
- Treats each input independently — no notion of sequence  
- Cannot remember past data  

RNNs:
- Can handle **variable-length sequences**  
- Use memory of previous steps  
- Are designed for **temporal or sequential tasks**

---

## 🔹 4. Types of RNNs  
- **Simple RNN** — basic recurrent network  
- **LSTM (Long Short Term Memory)** — handles long-term dependencies  
- **GRU (Gated Recurrent Unit)** — simpler, faster variant of LSTM  

---

## 🔹 5. Simple Keras RNN Example (with Output)

```python
from tensorflow import keras
import numpy as np

# Dummy sequence data: batch_size = 2, timesteps = 3, features = 4
X = np.array([
    [[1, 0, 0, 1],
     [0, 1, 1, 0],
     [1, 1, 0, 0]],

    [[0, 0, 1, 1],
     [1, 0, 1, 0],
     [0, 1, 0, 1]]
])

model = keras.Sequential([
    keras.layers.SimpleRNN(5, input_shape=(3, 4)),
    keras.layers.Dense(2, activation='softmax')
])

model.summary()

output = model.predict(X)
print("Model Output:\\n", output)
```

### 🔎 Expected Output
```
Model: "sequential"
_________________________________________________________________
 Layer (type)                Output Shape              Param #   
=================================================================
 simple_rnn (SimpleRNN)      (None, 5)                 50        
 dense (Dense)               (None, 2)                 12        
=================================================================
Total params: 62
Trainable params: 62
Non-trainable params: 0
_________________________________________________________________

1/1 ── 0s ──
Model Output:
 [[0.46 0.54]
  [0.48 0.52]]
```

This simple example demonstrates how a basic RNN processes a sequence and outputs a prediction — showing the core idea of recurrent computation and memory.

---

## 🔹 6. Recommended Resources for Deep Understanding

### 📺 Video Tutorials  
- *Introduction to RNNs + Forward Propagation* — https://www.youtube.com/watch?v=4KpRP-YUw6c&list=PLKnIA16_RmvYuWaPlRTC54KxSNLtNn&index=55  
- *Forward & Backward Propagation in RNNs* — https://www.youtube.com/watch?v=BjWqCcbusMM&list=PLKnIA16_RmvYuWaPlRTC54KxSNLtNn&index=56  

### 📄 Blog Articles & In-Depth Explanations  
- Introduction to RNNs — Analytics Vidhya  
  https://www.analyticsvidhya.com/blog/2017/12/introduction-to-recurrent-neural-networks/  
- Understanding Forward & Backward Propagation with RNNs — Medium  
  https://medium.com/@robin5002234/understanding-forward-and-backward-propagation-with-rnn-3ed2a6803e5b  

These cover both the **intuition** and the **mathematics** behind RNNs, including how gradients flow backward through time.

---

## 🔹 7. Summary

- ✅ RNNs are designed for sequential/time-series data.  
- ✅ They maintain memory via hidden states.  
- ✅ Useful for tasks where previous context matters (language, sequences, series).  
- ✅ For modern tasks needing longer memory, prefer **LSTM** or **GRU**.  

This folder explains **why we need RNNs**, how forward propagation works, and includes a simple runnable example — a good starting point for deeper experiments with sequence data.

