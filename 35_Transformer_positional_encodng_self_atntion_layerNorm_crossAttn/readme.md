# Transformers Learning Guide

This folder contains a curated list of video tutorials explaining the **key building blocks of the Transformer architecture**. Each video focuses on one concept, helping you understand how Transformers work from scratch.  

For a detailed textual explanation of Transformers, check this comprehensive blog:  
[https://mtsandra.github.io/blog/2022/transformers/](https://mtsandra.github.io/blog/2022/transformers/)

---

## Transformer Concepts & Videos

### 1. [Intro to Transformers](https://youtu.be/BjRVS2wTtcA?si=ofBj4VHsljgOdmP3)
An overview of the Transformer model, explaining why it was introduced, its advantages over RNNs and LSTMs, and the overall architecture.

---

### 2. [Self Attention Mechanism in Transformer](https://youtu.be/-tCKPl_8Xb8?si=F-naobKNCEbK72KW)
Self-attention allows each token in a sequence to **attend to all other tokens**, capturing contextual relationships dynamically rather than sequentially.

---

### 3. [Scaled Dot Product Attention](https://youtu.be/r7mAt0iVqwo?si=hYQojGcFA6hnRBet)
Explains how attention scores are computed as **dot products of queries and keys**, scaled for stability, and applied via softmax to weigh values appropriately.

---

### 4. [Multi Head Attention](https://youtu.be/bX2QwpjsmuA?si=1U-9FUqMmuyLXbR3)
Multiple attention heads allow the model to focus on **different parts of the input simultaneously**, enabling richer representation of the sequence.

---

### 5. [Positional Encoding](https://youtu.be/GeoQBNNqIbM?si=Tv2zP7yAT891EIo1)
Since Transformers lack recurrence, **positional encodings** provide the model with information about token positions in the sequence.

---

### 6. [Layer Normalization](https://youtu.be/qti0QPdaelg?si=5NBugs8SI9FvdUsr)
Layer normalization stabilizes training by normalizing inputs to each sub-layer, helping the model learn faster and preventing exploding gradients.

---

### 7. [Transformer Encoder Explained](https://youtu.be/Vs87qcdm8l0?si=L2Gl8aJyETntV86_)
Explains the **encoder**, which uses stacked self-attention and feed-forward layers to process input sequences into **context-rich embeddings**.

---

### 8. [Masked Attention](https://youtu.be/m6onaKFzF94?si=x0sQwvOahRyNAVRJ)
Masked attention prevents the model from **looking at future tokens** during training, ensuring the decoder predicts tokens autoregressively.

---

### 9. [Cross Attention](https://youtu.be/smOnJtCevoU?si=eG_gEKasqeSc1IJM)
Cross-attention allows the decoder to **attend to encoder outputs**, enabling it to use encoded information from the input sequence for generation.

---

### 10. [Transformer Decoder at Training Time Explained](https://youtu.be/DI2_hrAulYo?si=ZQ-GNjTVB6tM61bJ)
Shows how the **decoder** processes inputs during training, combining masked self-attention, cross-attention, and feed-forward layers to predict the next token.

---

### 11. [Transformer Decoder at Inference Time Explained](https://youtu.be/FtsMOzlwxws?si=CHZP_yrZZNztGTDX)
Explains the **decoder during inference**, generating tokens one at a time while using previously generated tokens as context.

---

## Summary

These videos cover the **core building blocks of a Transformer**:

- **Self-attention & multi-head attention** → learning relationships between tokens  
- **Positional encoding** → adding sequence order  
- **Encoder & decoder** → processing input and generating output  
- **Masked & cross attention** → controlling information flow in training and inference  

Watching them in order will give a strong foundation to understand and implement Transformer-based models like BERT, GPT, and more.

---

**Reference Blog:** [https://mtsandra.github.io/blog/2022/transformers/](https://mtsandra.github.io/blog/2022/transformers/)
