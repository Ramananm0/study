# ML-01 — Machine Learning Fundamentals
**Module:** Machine Learning | **Time:** ~2 hours | **Level:** Beginner

---

## Learning Objectives
- Understand what ML is and when to use it
- Know the 3 types of ML (supervised, unsupervised, reinforcement)
- Build your first ML model in Python (linear regression + classification)
- Understand bias, variance, overfitting
- Know what TinyML is (ML on embedded!)

---

## 1. What Is Machine Learning?

Traditional programming:
```
Rules + Data → Computer → Output
```

Machine Learning:
```
Data + Output → Computer → Rules (the model)
```

You show it thousands of examples. It figures out the pattern.

**When to use ML:**
- Rules are too complex to write manually (image recognition)
- Patterns change over time (anomaly detection)
- You have lots of data and want predictions (sensor forecasting)

**When NOT to use ML:**
- The rule is simple and known (use math/control theory instead)
- Data is very limited (<100 samples usually)
- You need explainability (medical/safety-critical systems)

---

## 2. Three Types of ML

### Supervised Learning (most common)
You give labelled data → model learns to predict labels.

```
Input: [temp=25, humidity=60] → Label: "Normal"
Input: [temp=85, humidity=90] → Label: "Overheating"

Model learns: "high temp + humidity → Overheating"
```

Used for: classification, regression, prediction.

### Unsupervised Learning
No labels — find hidden structure in data.

```
Input: 10,000 sensor readings (no labels)
Output: "There are 3 groups in this data"
```

Used for: clustering, anomaly detection, compression.

### Reinforcement Learning
An agent learns by trial and error. Reward good actions.

```
Robot arm tries to pick up object:
  Success → +10 reward
  Drop    → -5 reward
  Slowly learns optimal strategy
```

Used for: robotics, game playing, autonomous systems.

---

## 3. Key Terminology

```
Dataset    = your training examples (rows of data)
Feature    = an input variable (temperature, voltage, speed)
Label      = the output you're predicting (class, value)
Model      = the learned function f(features) → label
Training   = fitting the model to data
Inference  = using the trained model on new data
Epoch      = one pass through the entire training dataset
Batch      = subset of data processed at once
Loss       = how wrong the model is (lower = better)
Accuracy   = % correct predictions (for classification)
```

---

## 4. Your First Model — Linear Regression

Predicts a continuous value. "Draw the best straight line through the data."

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import train_test_split
from sklearn.metrics import mean_squared_error

# ── Generate fake sensor data ──────────────────────────────
# Suppose: voltage output = 0.1 × temperature + noise
np.random.seed(42)
temperatures = np.random.uniform(20, 100, 200)                    # 200 samples
voltages     = 0.1 * temperatures + np.random.normal(0, 0.5, 200) # add noise

# ── Reshape for sklearn (needs 2D input) ───────────────────
X = temperatures.reshape(-1, 1)   # shape (200, 1)
y = voltages                       # shape (200,)

# ── Split into training and test sets ─────────────────────
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)
# 80% for training, 20% for testing

# ── Train the model ────────────────────────────────────────
model = LinearRegression()
model.fit(X_train, y_train)

print(f"Coefficient (slope):  {model.coef_[0]:.4f}")    # should be ~0.1
print(f"Intercept:            {model.intercept_:.4f}")  # should be ~0

# ── Evaluate ───────────────────────────────────────────────
y_pred = model.predict(X_test)
mse    = mean_squared_error(y_test, y_pred)
rmse   = np.sqrt(mse)
print(f"RMSE: {rmse:.4f}")   # lower is better

# ── Predict a new value ────────────────────────────────────
new_temp = [[75]]
predicted_voltage = model.predict(new_temp)
print(f"At 75°C, predicted voltage: {predicted_voltage[0]:.3f}V")

# ── Plot ───────────────────────────────────────────────────
plt.scatter(X_test, y_test, alpha=0.5, label='Actual')
plt.plot(X_test, y_pred, color='red', label='Predicted')
plt.xlabel('Temperature (°C)')
plt.ylabel('Voltage (V)')
plt.legend()
plt.title('Linear Regression: Temp → Voltage')
plt.show()
```

---

## 5. Classification — Anomaly Detection for Embedded

Predict a class label (Normal vs Anomaly).

```python
import numpy as np
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import classification_report, confusion_matrix

# ── Simulate motor vibration data ─────────────────────────
# Features: [RMS vibration, temperature, RPM, current]
np.random.seed(42)
n = 1000

# Normal operation
normal = np.column_stack([
    np.random.normal(1.0, 0.2, n//2),   # RMS vibration
    np.random.normal(40,  5,   n//2),   # temperature
    np.random.normal(1500,100, n//2),   # RPM
    np.random.normal(5.0, 0.5, n//2),   # current
])

# Fault conditions
fault  = np.column_stack([
    np.random.normal(3.5, 0.5, n//2),   # high vibration
    np.random.normal(70,  8,   n//2),   # high temp
    np.random.normal(1450,200, n//2),   # unstable RPM
    np.random.normal(7.0, 1.0, n//2),   # high current
])

X = np.vstack([normal, fault])
y = np.array([0]*( n//2) + [1]*(n//2))  # 0=normal, 1=fault

# ── Train ──────────────────────────────────────────────────
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)

clf = RandomForestClassifier(n_estimators=100, random_state=42)
clf.fit(X_train, y_train)

# ── Evaluate ───────────────────────────────────────────────
y_pred = clf.predict(X_test)
print(classification_report(y_test, y_pred, target_names=['Normal','Fault']))
print("Confusion Matrix:")
print(confusion_matrix(y_test, y_pred))

# ── Feature importance ─────────────────────────────────────
features = ['Vibration', 'Temperature', 'RPM', 'Current']
importance = clf.feature_importances_
for f, imp in sorted(zip(features, importance), key=lambda x: -x[1]):
    print(f"  {f}: {imp:.3f}")

# ── Predict on new sensor data ─────────────────────────────
new_reading = [[3.8, 72, 1430, 7.2]]   # looks like a fault
prediction  = clf.predict(new_reading)
confidence  = clf.predict_proba(new_reading)
print(f"\nPrediction: {'FAULT' if prediction[0] else 'NORMAL'}")
print(f"Confidence: Normal={confidence[0][0]:.2%}, Fault={confidence[0][1]:.2%}")
```

---

## 6. Overfitting and Underfitting

```
Underfitting:  Model too simple → misses patterns
               Training accuracy low, test accuracy low

Good fit:      Model captures true pattern
               Training accuracy high, test accuracy high (close to train)

Overfitting:   Model memorizes training data → fails on new data
               Training accuracy very high, test accuracy much lower
```

```python
from sklearn.tree import DecisionTreeClassifier

# Overfit: max_depth=None → tree memorizes every sample
overfit = DecisionTreeClassifier(max_depth=None)
overfit.fit(X_train, y_train)
print(f"Overfit  - Train: {overfit.score(X_train,y_train):.2%}  Test: {overfit.score(X_test,y_test):.2%}")

# Good: max_depth=5 → generalizes better
good = DecisionTreeClassifier(max_depth=5)
good.fit(X_train, y_train)
print(f"Good fit - Train: {good.score(X_train,y_train):.2%}  Test: {good.score(X_test,y_test):.2%}")
```

**Fixes for overfitting:**
- More training data
- Simpler model (reduce depth, fewer features)
- Regularization (penalty for complexity)
- Cross-validation

---

## 7. Neural Networks — The Concept

```
Input Layer      Hidden Layers      Output Layer
[temp  ] ──┐
[voltage]   ├──► [node] ──► [node] ──► [Normal/Fault]
[current]   │    [node]     [node]
[RPM   ] ──┘    [node]
```

Each "node" computes: `output = activation(weights × inputs + bias)`

```python
from sklearn.neural_network import MLPClassifier

# MLP = Multi-Layer Perceptron (basic neural network)
nn = MLPClassifier(
    hidden_layer_sizes=(64, 32),   # 2 hidden layers: 64 and 32 neurons
    activation='relu',
    max_iter=500,
    random_state=42
)
nn.fit(X_train, y_train)
print(f"Neural Net - Test accuracy: {nn.score(X_test, y_test):.2%}")
```

For deep learning, use **PyTorch** or **TensorFlow** (covered in ML-02).

---

## 8. TinyML — Machine Learning ON Your STM32

TinyML runs ML models directly on microcontrollers. No cloud needed.

```
Traditional ML:  Sensor → MCU → WiFi → Cloud → Prediction → back
TinyML:          Sensor → MCU → Prediction (all local!)

Benefits: no latency, no internet, privacy, less power
```

Example: gesture recognition on STM32 using TensorFlow Lite Micro
```
1. Train model on PC (Python + TensorFlow)
2. Convert to .tflite (TensorFlow Lite format)
3. Convert to C array (xxd -i model.tflite > model.h)
4. Deploy on STM32 using TF Lite Micro library
5. MCU reads IMU → runs model → outputs gesture class

Model size: typically 10-100KB (fits in STM32F7's 1MB flash!)
```

---

## 9. ML Workflow Summary

```
1. COLLECT DATA
   └── sensors, logs, databases, web scraping

2. CLEAN DATA
   └── handle missing values, outliers, wrong types

3. EXPLORE DATA (EDA)
   └── plots, statistics, understand patterns

4. FEATURE ENGINEERING
   └── extract meaningful inputs for the model

5. TRAIN / VALIDATE
   └── fit model, tune hyperparameters, cross-validate

6. EVALUATE
   └── accuracy, precision, recall, F1, RMSE

7. DEPLOY
   └── save model, serve predictions, monitor drift
```

---

## Exercises

1. Collect temperature data from your STM32 via UART for 10 minutes. Use linear regression to predict future temperature 30 seconds ahead.

2. Build a classifier that detects "vibration anomaly" from 4 features. Compare: Decision Tree, Random Forest, SVM. Which performs best?

3. Implement a simple anomaly detector: train on normal data only, flag anything more than 3 standard deviations from the mean as anomaly (statistical baseline — no ML library needed).

4. Research: how does X-CUBE-AI (STM32 AI tool) convert a Keras model to C code? What are the flash/RAM requirements for a simple 2-class classifier?

---

## Key Takeaways

- ML = learn patterns from data automatically
- Supervised: labelled data → predict labels
- Classification: discrete output (Normal/Fault)
- Regression: continuous output (temperature, voltage)
- Always split data: train/test/validation
- Overfitting = memorising, not learning
- TinyML brings ML to your STM32 and ESP32

---

**Next:** ML-02 — Deep Learning with PyTorch
