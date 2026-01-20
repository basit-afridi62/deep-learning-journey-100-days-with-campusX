# 🔁 Backpropagation & Challenges in RNNs (Vanishing / Exploding Gradients)

## 🎯 What this document covers  
- How backpropagation works in a Recurrent Neural Network (RNN)  
- Why RNNs suffer from **vanishing** or **exploding gradients**  
- The impact of activation functions and Long-Term Dependencies (LTD) on those problems  
- References for deeper reading & video explanation  

---

## 1. How Backpropagation Works in RNNs  

RNNs process sequences by maintaining a **hidden state** that carries over across time steps.  
During training, gradients flow **through time** — this is called **Backpropagation Through Time (BPTT)**.  

At each time step, gradients are multiplied repeatedly (for each time-step) — both for updating weights and propagating error backwards across the sequence.  

This process is described in detail in:  
[Understanding Forward and Backward Propagation with RNN — Medium article]  
(https://medium.com/@robin5002234/understanding-forward-and-backward-propagation-with-rnn-3ed2a6803e5b)

Because of this repeated multiplication, two major problems can arise: **vanishing gradients** and **exploding gradients**.

---

## 2. The Gradient Problems: Vanishing & Exploding  

### 🟡 Vanishing Gradient  
- Happens when gradients become **very small** after many time-steps.  
- Common when using activation functions like **sigmoid** or **tanh**.  
- Leads to **very slow learning** or inability to learn **long-term dependencies** (LTD).  

### 🔴 Exploding Gradient  
- Happens when gradients become **very large** after repeated multiplications.  
- Means the model weights get **very large updates** — leads to **unstable training**, divergence, numeric overflow.  

These issues are common in vanilla RNNs, especially for long sequences or deep time-unrolled networks.

A nice explanation of various problems with RNN (including vanishing & exploding gradients) is available here:  
[Problems with RNN – Medium article]  
(https://medium.com/@abhishekjainindore24/problems-with-rnn-9db2a0ba58f5)

---

## 3. Role of Activation Functions & LTD (Long-Term Dependencies)  

- Activation functions like **sigmoid** and **tanh** squash outputs between fixed ranges — this tends to push gradients toward zero when chaining many time-steps → leads to **vanishing gradients**.  
- If the recurrent weight or gradients slightly exceed 1, repeated multiplication over many time steps can cause **exploding gradients**.  
- Because RNNs try to model **long-term dependencies (LTD)** — remembering information from many steps ago — these gradient issues make it **very hard** for vanilla RNNs to learn long-range patterns.  

---

## 4. Solutions (why we often use LSTM / GRU instead of vanilla RNN)  

To mitigate these problems, modern sequence models use:

- **LSTM (Long Short-Term Memory)**  
- **GRU (Gated Recurrent Unit)**  

These use **gates** to control flow of information, avoid repeated plain multiplications over many time-steps, and thus greatly reduce vanishing/exploding gradient issues.  

---

## 5. See It in Action – Video Explanation  

📺 Check this helpful video that explains RNN backpropagation & gradient problems visually:
https://www.youtube.com/watch?v=OvCz1acvt-k&list=PLKnIA16_RmvYuZauWaPlRTC54KxSNLtNn&index=59
https://www.youtube.com/watch?v=AWHSZzp96kM&list=PLKnIA16_RmvYuZauWaPlRTC54KxSNLtNn&index=60  

---

## 6. Summary — What You Should Remember  

- RNNs use **Backpropagation Through Time (BPTT)** — gradient flows across time steps.  
- Vanilla RNNs often fail on **long sequences** due to **vanishing** or **exploding gradients**.  
- Choice of **activation function** and **network depth (sequence length)** heavily impacts learning stability.  
- Because of these problems, **LSTM / GRU** (gated RNNs) are the go-to choice for real-world tasks needing memory.  
- Always be careful when using vanilla RNNs for long-range tasks or long sequences.  

---

✍️ **Author: Abdul Basit**
