# 💬 Sentiment Analysis through RNN  

This folder demonstrates how to perform **sentiment analysis** using Recurrent Neural Networks (RNN).  
It includes two different preprocessing approaches: **integer encoding** and **embedding encoding**, along with model training and evaluation.

---

## 🎓 Study Resource  
📺 **YouTube Video (Highly Recommended):**  
https://www.youtube.com/watch?v=JgnbwKnHMZQ&list=PLKnIA16_RmvYuZauWaPlRTC54KxSNLtNn&index=57  

---

## 🧩 Why Use RNN for Sentiment Analysis?  

- Text is **sequential**, and meaning depends on *context*.  
- RNNs maintain a **hidden state** that carries information from previous words.  
- They can distinguish patterns like:  
  - “good” vs “not good”  
  - “I hated the movie at first, but loved the ending”  
- RNNs are ideal for tasks requiring sequence understanding such as:  
  - Sentiment classification  
  - Language modeling  
  - Sequence prediction  

---

## 📄 Notebook Summaries  

### 🔹 `integer_encoding_simpleRNN.ipynb`  
- Converts words to **integer sequences**.  
- RNN model structure:  
  `Embedding → SimpleRNN → Dense(sigmoid)`  
- Architecture of the models onde in code:  
  ![Integer Encoding RNN](integer_encoding_simpleRNN.PNG)

---

### 🔹 `embeddings_encoding_simpleRNN.ipynb`  
Uses **Embedding Layer** to convert words into dense vectors.  
This representation captures semantic meaning better than raw integer encoding.

Examples of pretrained embeddings you can optionally use:  
- **GloVe** (Global Vectors)  
- **Word2Vec**  
- **FastText**  

(This notebook uses the built-in Keras `Embedding` layer — which learns embeddings during training.)  

-Architecture of the models onde in code:  
![Embedding Encoding RNN](embeddings_encoding_simpleRNN.PNG)

---

## 🧑‍💻 Example RNN Architecture (Keras)

```python
from tensorflow import keras
from tensorflow.keras import layers

model = keras.Sequential([
    layers.Embedding(input_dim=vocab_size, output_dim=embedding_dim, input_length=max_len),
    layers.SimpleRNN(64),
    layers.Dense(1, activation='sigmoid')
])

model.compile(
    optimizer='adam',
    loss='binary_crossentropy',
    metrics=['accuracy']
)

history = model.fit(X_train, y_train, epochs=5, validation_data=(X_val, y_val))
```

This simple architecture shows how sentiment classification works using sequential text input.

---

## ✅ Best Practices  

- Prefer **embedding encoding** for better semantic performance.  
- Always **pad sequences** to the same length.  
- Use dropout or smaller RNN units to avoid **overfitting**.  
- Experiment with:  
  - **GRU**  
  - **LSTM**  
  - **Bidirectional RNNs**  

These often perform better than vanilla SimpleRNN.

---

## ✍️ Author  
**Abdul Basit**

---
