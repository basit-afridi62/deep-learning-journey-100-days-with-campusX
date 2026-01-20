# 🔧 Activation Functions in Deep Learning  

📚 **Further Study:**  
- 📝 [Activation Functions in Deep Learning: A Complete Guide](https://medium.com/@bsravani191/activation-functions-in-deep-learning-a-complete-guide-f24a3bb8c8cc) by Sravani Reddy Bokka  

---

## 🎯 Overview  

Activation functions are the unsung heroes of neural networks. Without them, a network with many layers would still reduce to a linear model. They introduce **non-linearity**, enabling neural networks to learn complex patterns. :contentReference[oaicite:0]{index=0}  

Here’s what they do:  
- They decide whether a neuron should be “activated” or pass its signal forward. :contentReference[oaicite:1]{index=1}  
- They enable each layer to learn different levels of abstraction rather than only stacking linear transformations. :contentReference[oaicite:2]{index=2}  
- They influence training dynamics because they affect gradients and signal flow. :contentReference[oaicite:3]{index=3}  

---

## 📋 Common Activation Functions  

| Function         | Range                  | Typical Use Case                                   | Notes                                      |
|------------------|------------------------|---------------------------------------------------|--------------------------------------------|
| **Linear**       | (−∞, +∞)               | Regression output layer                            | No non-linearity → stacking layers pointless :contentReference[oaicite:4]{index=4} |
| **Sigmoid**      | (0, 1)                 | Binary classification                              | Prone to vanishing gradients; not zero-centered :contentReference[oaicite:5]{index=5} |
| **Tanh**         | (−1, 1)                | Hidden layers when data is centered               | Zero-centered but still vanishing at extremes :contentReference[oaicite:6]{index=6} |
| **ReLU**         | [0, ∞)                 | Default hidden activation in many architectures   | Simple and efficient; “dying ReLU” issue possible :contentReference[oaicite:7]{index=7} |
| **Leaky ReLU**   | (αx for x<0, x for x≥0)| Deep networks, GANs                                | Fixes dying ReLU by giving small slope when x<0 :contentReference[oaicite:8]{index=8} |
| **Softmax**      | (0,1), sums to 1       | Multi-class classification output layer            | Produces class probabilities :contentReference[oaicite:9]{index=9} |
| **Swish**        | Varies                 | Cutting-edge deep models                           | Smooth non-monotonic; sometimes outperforms ReLU :contentReference[oaicite:10]{index=10} |

---

## 📌 Choosing the Right Activation  

- For **hidden layers**, ReLU and its variants (Leaky ReLU, etc.) are safe defaults for most tasks.  
- For **output layer**:  
  - Use *sigmoid* for binary classification.  
  - Use *softmax* for multi-class classification.  
  - Use *linear* for regression. :contentReference[oaicite:11]{index=11}  
- If you find your network **plateauing** or suffering from vanishing gradients, consider smoother activations like Swish or parameterized variants.  
- Be aware of special issues: e.g., with ReLU, some neurons may never activate (“dying ReLU”); choose Leaky/ReLU variants if this arises.  

---

✍️ **Author:** Abdul Basit  
