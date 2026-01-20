# 🧠 Early Stopping with Keras Callback  

![Before Early Stopping](before_early_stop.PNG)
![Callback Parameters](callback_paramters_for_early_stopping.PNG)
![After Early Stopping](after_early_stop.PNG)

---

## 📘 Overview  

**Early Stopping** is one of the most essential **regularization techniques** in deep learning used to prevent **overfitting** and improve **generalization**.  

It works by **monitoring a specific metric** (like validation loss or accuracy) during training and **stopping the training automatically** when the performance on the validation set stops improving.

---

## ⚙️ Key Idea  

While training a deep learning model, if the **validation loss** starts increasing while the **training loss** keeps decreasing, it means the model has begun to **overfit**.  
**EarlyStopping** monitors this situation and halts training once it detects that the model is no longer improving — saving time and improving model robustness.

---

## 🧩 Keras `EarlyStopping` Callback  

Keras provides a built-in callback class called [`EarlyStopping`](https://keras.io/api/callbacks/early_stopping/) that makes implementing this technique straightforward.

### Example Implementation  

```python
from tensorflow.keras.callbacks import EarlyStopping

# Define early stopping criteria
early_stop = EarlyStopping(
    monitor='val_loss',     # Metric to monitor (validation loss)
    patience=3,             # Number of epochs with no improvement after which training will be stopped
    restore_best_weights=True,  # Restore model weights from the epoch with the best value of the monitored metric
    min_delta=0.001,        # Minimum change in the monitored metric to qualify as an improvement
    mode='min',             # 'min' for loss, 'max' for accuracy or F1-score
    verbose=1
)

# Fit model with early stopping
history = model.fit(
    X_train, y_train,
    validation_data=(X_val, y_val),
    epochs=50,
    batch_size=32,
    callbacks=[early_stop]
)
