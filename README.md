# ✈️ NASA Turbofan Engine Failure Prediction  
### LSTM-Based Time-Series Classification (C-MAPSS)

This project focuses on predicting **engine failure risk** using multivariate time-series sensor data from the **NASA C-MAPSS Turbofan Engine Degradation dataset**.

The task is formulated as a **time-series classification problem**, where historical sensor readings are used to determine whether an engine is approaching failure within a predefined horizon.

The project is implemented in a **single end-to-end notebook**, covering data analysis, sequence construction, multiple modeling strategies, and evaluation.

---

## 🎯 Project Goal

The main goal of this project is to explore and compare different **sequence modeling approaches** for predictive maintenance, while ensuring a correct time-series workflow and avoiding data leakage.

The project demonstrates:
- structured time-series EDA,
- correct label construction from degradation data,
- multiple LSTM-based modeling strategies,
- comparison of architectural and loss-function choices.

---

## 📊 Dataset

- Dataset: **NASA C-MAPSS Turbofan Engine Degradation**
- Data type: Multivariate time series
- Entities: Multiple engines (`unit`)
- Time dimension: Engine operating cycles
- Target: **Failure risk classification**

The classification target is derived from Remaining Useful Life (RUL) by applying a threshold, for example:
- `0` — Engine operating normally
- `1` — Engine approaching failure (within a defined number of cycles)

---

## 🧪 Project Structure
```
NASA_Turbofan_LSTM_Classification/
├── notebooks/
│ └── NASA_Turbofan_LSTM_Classification.ipynb
├── README.md
└── requirements.txt
```

---

## 🔍 Exploratory Data Analysis (EDA)

The notebook includes time-series specific EDA, such as:

- dataset structure and integrity checks,
- number of cycles per engine,
- sensor behavior over time and degradation trends,
- correlation analysis between sensors,
- basic sanity checks and outlier inspection.

---

## 🧠 Modeling Approaches

Several modeling strategies are implemented and compared within the same notebook:

### 1️⃣ Baseline LSTM
- Simple LSTM architecture
- Binary classification objective
- Reference baseline for comparison

### 2️⃣ LSTM with Focal Loss
- Custom loss function to address class imbalance
- Improved focus on hard-to-classify failure cases

### 3️⃣ LSTM with Moving Average Features
- Temporal smoothing of sensor signals
- Noise reduction for more stable sequence learning

### 4️⃣ Hyperparameter Optimization with Optuna
- Automated search over architecture and training parameters
- Objective-driven optimization based on validation performance

### 5️⃣ Bidirectional LSTM (BiLSTM)
- Forward and backward temporal context modeling
- Comparison with unidirectional LSTM

### 6️⃣ CNN + LSTM Hybrid Model
- 1D convolutional layers for local feature extraction
- LSTM layers for long-term temporal dependencies

---

## 🔑 Time-Series Integrity

To ensure a realistic and leakage-free setup:

- sequences are generated **per engine** in chronological order,
- data splitting is performed by engine units, not by random rows,
- feature scaling is fitted on training data only,
- test engines remain completely unseen during training.

These constraints reflect real-world predictive maintenance scenarios.

---

## 📊 Evaluation Metrics

Model performance is evaluated using metrics suitable for binary classification in predictive maintenance:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- ROC and Precision–Recall curves

Special attention is paid to **false negatives**, as missing an upcoming engine failure is critical.

---

## 🛠️ Tools & Libraries

- Python
- pandas, numpy
- scikit-learn
- matplotlib, seaborn
- TensorFlow / Keras
- Optuna

All dependencies are listed in `requirements.txt`.

---

## 📌 Status

🚧 Work in progress  
The notebook may be extended with additional sequence modeling ideas or further error analysis.