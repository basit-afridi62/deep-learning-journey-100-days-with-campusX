# ⚙️ Feature Scaling & Normalization in Machine Learning

---

## 🎯 Overview

Feature Scaling (also known as **Normalization** or **Standardization**) is a crucial preprocessing step in machine learning, especially when different features have **varying units or magnitudes**.

Without scaling, large-valued features dominate smaller-valued ones, leading to **biased model training** and **poor accuracy**.

---

## 🧠 Problem Example

We used the dataset **`Social_Network_Ads.csv`**, which includes:
- `Age`
- `EstimatedSalary`
- `Purchased` (target)

Initially, the model gave **~60% accuracy**, because it assigned **more importance to the “EstimatedSalary” column** (having larger numerical values) compared to “Age”.

---

## 📉 Before Normalization

The model accuracy was stuck around 60%, showing that **unscaled features caused imbalance in learning**.

![Accuracy Without Normalization](accuracy_without_normalization.PNG)

---

## 📈 After Applying Normalization

After applying **Min–Max Scaling (Normalization)**, all features were brought into the same range \([0, 1]\).  
This improved the model’s ability to learn equally from both features, increasing accuracy significantly.

![Accuracy After Normalization](accuracy_after_normalization.PNG)

---

## 🧮 Common Feature Scaling Techniques

| Method                              | Formula                                        | Range            | Use Case                    |
| ----------------------------------- | ---------------------------------------------- | ---------------- | --------------------------- |
| **Normalization (Min–Max Scaling)** | ( X' = \frac{X - X_{min}}{X_{max} - X_{min}} ) | [0, 1]           | Neural networks, image data |
| **Standardization (Z-score)**       | ( X' = \frac{X - \mu}{\sigma} )                | Mean = 0, SD = 1 | Linear models, SVMs, PCA    |
| **Robust Scaling**                  | ( X' = \frac{X - \text{median}}{\text{IQR}} )  | Depends          | When data has outliers      |

---

## 💡 Summary

✅ **Before scaling** → Model biased due to magnitude differences  
✅ **After scaling** → Features treated equally → better accuracy  
✅ **Key takeaway:** Always scale features before training models, especially those using distance-based or gradient-based algorithms.

---

## 📚 Further Reading

- 📝 [Keras Preprocessing – Normalization Layer](https://keras.io/api/layers/preprocessing_layers/numerical/normalization/)
- 📊 [Scikit-learn Feature Scaling Guide](https://scikit-learn.org/stable/modules/preprocessing.html)
