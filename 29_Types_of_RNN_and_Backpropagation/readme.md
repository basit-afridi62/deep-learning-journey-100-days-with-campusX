# 📚 Recurrent Neural Networks (RNN) — Types & Sentiment Analysis Examples  

## 🔗 References & Learning Resources  
- 📝 [Types of Recurrent Neural Networks in TensorFlow – GeeksforGeeks](https://www.geeksforgeeks.org/deep-learning/types-of-recurrent-neural-networks-rnn-in-tensorflow/)  
- 🎥 [YouTube Video on RNN Types and Explanation](https://www.youtube.com/watch?v=TkOBxzhIySg&list=PLKnIA16_RmvYuZauWaPlRTC54KxSNLtNn&index=58)  

---

## 🔹 What are the RNN Types  

An RNN treats data as sequences — but the **shape of input and output** might change depending on problem. Common types:

| Type | Description |
|------|-------------|
| **One-to-One** | Standard neural network: single input → single output (not really sequential) |
| **One-to-Many** | Single input → sequence output (e.g. image captioning) |
| **Many-to-One** | Sequence input → single output (e.g. sentiment classification) |
| **Many-to-Many** | Sequence input → sequence output (e.g. language translation) |

Visual diagrams:  
![One-to-One RNN](one_to_one_RNN.PNG)  
![One-to-Many RNN](one_to_many_RNN.PNG)  
![Many-to-One RNN](many_to_one_RNN.PNG)  
![Many-to-Many RNN](many_to_many_RNN.PNG)  

These four types cover most use cases for RNN-based models.  

---

## ✅ Why It Matters  

- **Many-to-One**: Great for tasks like sentiment analysis or classification from a variable-length sequence.  
- **Many-to-Many**: Useful for translation, text generation, sequential labeling.  
- **One-to-Many**: Useful for tasks like generating a sequence from a static input (e.g. image → caption).  

Using the right RNN type ensures your model matches the input/output nature of your problem.  

---

## 🧑‍💻 Sentiment Analysis via RNN — Example Work  

Inside this project, you have two variations (see notebooks + screenshots):

- `integer_encoding_simpleRNN.ipynb` — integer-encoding of text & feeding into RNN  
- `embeddings_encoding_simpleRNN.ipynb` — using embedding layer (word embeddings) + RNN  

Using embeddings helps the model capture semantic similarity between words (e.g. “good” vs “great”) — leads to better classification than naive integer encoding.  

You could also experiment with **pre-trained embeddings** (like GloVe or Word2Vec) to further improve performance.  

---

## 🔧 Simple Keras RNN Template for Sentiment Analysis  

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

history = model.fit(X_train, y_train, validation_data=(X_val, y_val), epochs=5)
```

This template works whether you use integer-encoding or embedding-encoding of your text data.  

---

## 🧩 Summary  

- There are different types of RNNs depending on input/output sequence format (one-to-one, many-to-one, etc.).  
- Use **Many-to-One** for sentiment analysis (sequence → single label).  
- Embedding-based RNNs yield better results than integer-encoding, because embeddings carry semantic information.  
- Pre-trained embeddings (e.g. GloVe, Word2Vec) can further enhance performance.  
- Choose the correct RNN type to match your data and task timing.  

---

✍️ **Author:** Abdul Basit  
