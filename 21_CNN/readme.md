# 🧠 Convolutional Neural Networks (CNN) — Complete README

This README provides a complete, beginner-friendly but detailed guide to understanding **Convolutional Neural Networks (CNNs)**. It includes learning resources, videos, articles, theory, and the architecture of **LeNet-5** by Yann LeCun written in code-like format.

---

## 🎥 Start Here — CNN Explanation Video (Highly Recommended)

👉 **Watch this video:**  
https://youtu.be/hDVFXf74P-U?si=GaXJNfyKn4da23Gz  

📌 **Important:** After this video, watch **5 to 6 videos ahead of it in the same playlist**.  
Those videos gradually build the full intuition for CNNs (filters, kernels, padding, stride, feature maps, pooling, etc.).

---

## 📘 Additional Must-Read Resources

### 🧩 1. Understanding CNNs (Best Article)
This explains CNNs from scratch — filters, convolutions, feature extraction, pooling, and more.

🔗 https://learnopencv.com/understanding-convolutional-neural-networks-cnn/

### 🔁 2. Convolution + Backpropagation (Mathematics)
This article walks through how CNN backpropagation works for filters and convolution operations.

🔗 https://pavisj.medium.com/convolutions-and-backpropagations-46026a8f5d2c

---

## 📄 Lecture Files Included

You can access these two lecture files directly:

📌 **C_05_Overfeat2.pptx**  
📎 *![](C_04_CNNs.pdf)*

📌 **C_04_CNNs.pdf**  
📎 *![](C_05_Overfeat2.pptx)*

*(Add your actual links once uploaded in GitHub/Drive.)*

---

## 🧠 What Are CNNs?

CNNs (Convolutional Neural Networks) are a class of deep neural networks primarily used for:

- Image classification  
- Object detection  
- Face recognition  
- Medical imaging  
- OCR  
- Video analysis  

CNNs work by using **convolution filters** to extract spatial features automatically.

### 📌 Components:
- Convolution Layer  
- ReLU Activation  
- Pooling Layer (Max/Avg Pooling)  
- Fully Connected Layers  
- Softmax / Sigmoid Output  

---

## 🏛 CNN Pipeline (Simplified)

1. Input Image  
2. Convolution + ReLU  
3. Convolution + ReLU  
4. Pooling  
5. Convolution + ReLU  
6. Pooling  
7. Flatten  
8. Fully Connected Layers  
9. Output Layer  

---

## 🏛 LeNet-5 Architecture (Yann LeCun, 1998)

Below is the **official LeNet-5 architecture** written in clean pseudo-code format:

```python
# LeNet-5 Architecture

LeNet5 = [
    Input(shape=(32, 32, 1)),

    # Layer 1: Convolution
    Conv2D(filters=6, kernel_size=5, stride=1, activation='tanh'),  # Output: 28x28x6
    AvgPool(pool_size=2, stride=2),                                # Output: 14x14x6

    # Layer 2: Convolution
    Conv2D(filters=16, kernel_size=5, stride=1, activation='tanh'), # Output: 10x10x16
    AvgPool(pool_size=2, stride=2),                                # Output: 5x5x16

    # Layer 3: Convolution (no pooling)
    Conv2D(filters=120, kernel_size=5, stride=1, activation='tanh'), # Output: 1x1x120

    # Fully Connected Layers
    Dense(84, activation='tanh'),
    Dense(10, activation='softmax')
]
