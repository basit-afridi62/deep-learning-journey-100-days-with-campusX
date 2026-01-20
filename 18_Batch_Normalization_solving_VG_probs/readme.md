# 🧪 Batch Normalization in Neural Networks  

📚 **Further Study:**  
- 📝 [Batch Normalization – Deep Learning Techniques](https://www.numberanalytics.com/blog/batch-normalization-deep-learning-techniques)  
- 📖 [Introduction to Batch Normalization (Analytics Vidhya)](https://www.analyticsvidhya.com/blog/2021/03/introduction-to-batch-normalization/)  

---

## 🎯 Overview  

Batch Normalization (Batch Norm) is a technique used to make deep neural networks train faster and more reliably by normalizing layer inputs during training.  

It addresses several challenges including:  
- Shifting input distributions to layers (often referred to as *internal covariate shift*)  
- Vanishing and exploding gradients  
- Sensitivity to weight initialization and learning-rate settings  

---

## ⚙️ How It Works  

During training, for each mini-batch and for each activation dimension:  
1. Compute the batch mean µ_B and batch variance σ²_B.  
2. **Normalize**:  
   \[
     \hat{x} = \frac{x - \mu_B}{\sqrt{\sigma^2_B + \epsilon}}
   \]  
3. **Scale and shift** using learnable parameters γ (gamma) and β (beta):  
   \[
     y = \gamma \hat{x} + \beta
   \]  
4. Use y as input to the next layer or activation.  

At inference time, the layer uses running averages of mean and variance rather than the mini-batch values.  

---

## 🧠 Why It Helps  

- **Speeds up training**: With more stable input distributions, higher learning rates can be used without instability.  
- **Regularizes the model**: Mini-batch statistics introduce noise into activations, reducing overfitting.  
- **Reduces sensitivity** to initialization and learning-rate hyperparameters.  
- Helps maintain gradient flow even in **very deep networks**, enabling training of architectures with many layers.  

---

## ✅ Practical Considerations  

- Insert Batch Norm *after* the linear/convolution layer and *before* the activation (though practices vary).  
- Use larger batch sizes when possible — very small batches can make normalization unstable.  
- If batch size is tiny (e.g., batch = 1 or 2), other normalization methods (LayerNorm, GroupNorm) may be preferable.  
- In frameworks like Keras/TensorFlow:  
  ```python
  tf.keras.layers.BatchNormalization()
