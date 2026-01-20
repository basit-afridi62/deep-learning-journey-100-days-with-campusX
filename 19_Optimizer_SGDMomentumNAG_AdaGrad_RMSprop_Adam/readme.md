# 🧠 Optimizers in Deep Learning: Overview, Pros & Cons  

📚 **Further Study:**  
- 📝 [Optimization Rule in Deep Neural Networks – GeeksforGeeks](https://www.geeksforgeeks.org/deep-learning/optimization-rule-in-deep-neural-networks/)  
- 📖 [Types of Optimizers in Deep Learning: A Comprehensive Guide – Medium](https://medium.com/@sushmita2310/types-of-optimizers-in-deep-learning-a-comprehensive-guide-af258d6acf66)  

---

## 🎯 What are Optimizers?  
In deep learning, an **optimizer** determines how a model’s parameters (weights & biases) are updated to minimize the **loss function**.  
It decides the direction and size of each “step” in the **error landscape**, ensuring the model learns efficiently rather than moving randomly or diverging.

---

## 📊 Visualization  

![Optimizer Comparison Output](Capture.PNG)  

In the figure above, different optimizers were applied to the same model.  
Notice how each optimizer’s **convergence pattern** differs — some oscillate before settling, while others quickly stabilize.  
This visual highlights that **no single optimizer is best for all tasks**; the ideal choice depends on dataset size, noise, architecture, and learning rate.

---

## 📋 Major Optimizers: Their Behavior, Strengths & Weaknesses  

| **Optimizer** | **Description** | **Pros** | **Cons** |
|----------------|-----------------|-----------|-----------|
| **SGD (Stochastic Gradient Descent)** | Updates parameters after each sample or small subset | Simple, efficient for large datasets | Noisy updates, may converge slowly, can get stuck on saddle points |
| **Mini-Batch GD** | Uses small batches of data for updates | More stable than SGD, less memory than full GD | Requires tuning of batch size; still may get stuck in local minima |
| **SGD + Momentum** | Adds a velocity term: `update = momentum × prev_update + gradient` | Faster convergence, reduces oscillations | Needs momentum tuning; may overshoot minima |
| **Nesterov Accelerated Gradient (NAG)** | Applies momentum first, then corrects with a lookahead gradient | Faster and more stable than standard momentum | More complex implementation; sensitive to hyperparameters |
| **AdaGrad** | Adapts learning rate per parameter using accumulated squared gradients | Great for sparse data (e.g., NLP, text) | Learning rate shrinks too much over time → can stall training |
| **RMSProp** | Uses exponential moving average of squared gradients | Prevents excessive decay; stable for many DL tasks | Requires tuning decay rate; extra memory and compute |
| **Adam (Adaptive Moment Estimation)** | Combines Momentum (1st moment) + RMSProp (2nd moment) | Fast convergence, adaptive learning rate, widely used | Higher memory cost; may generalize worse in some cases |

---

## 🔍 Best Practice Notes  

✅ **Adam** – Default choice for most deep learning tasks due to adaptivity and robustness.  
⚙️ **SGD + Momentum / NAG** – Preferred for large-scale or deep architectures; better generalization in some cases.  
🧮 **AdaGrad** – Useful for sparse data or text embeddings, but monitor for decayed learning rates.  
📈 **RMSProp** – Great for RNNs and models needing adaptive rates without full Adam complexity.  
⚡ Always **tune learning rate**, batch size, and decay/momentum parameters for optimal performance.  

---

## ✅ Summary  

Choosing the right optimizer dramatically affects:  
- 🚀 **Convergence speed**  
- 🎯 **Training stability**  
- 🧩 **Final model accuracy & generalization**

No single optimizer is universally best — experiment based on your problem type and data characteristics.  
Use the strengths & weaknesses above as a practical guide for selection and tuning.  

---

✍️ **Author:** Abdul Basit  
