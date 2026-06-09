# ⚡ Eskom Electricity Demand Forecasting
### Neural Network Hyperparameter Optimisation

**Author:** Erskine Brister Shikonele | Student No: 218182406  
**Module:** EIARI4A — Artificial Intelligence  
**Institution:** Vaal University of Technology  

---

## 📋 Overview

A deep learning project that trains and optimises multiple neural network architectures to forecast South Africa's national electricity demand using real Eskom grid data. The goal is to systematically tune hyperparameters across models and identify the configuration that minimises overfitting while achieving the lowest Mean Absolute Error (MAE) on unseen data.

---

## 📊 Dataset

| Property | Value |
|---|---|
| File | `ESK2033.csv` |
| Records | 43,824 hourly observations |
| Features | 42 columns — generation, demand, renewables, capacity factors |
| Target Variable | `RSA Contracted Demand` (MW) |
| Source | Eskom National Electricity Grid |

The target variable represents South Africa's total contracted electricity demand per hour in megawatts.

---

## 🧠 What Was Built

Multiple neural network models were trained and compared, each with different hyperparameter configurations:

| What Was Tuned | Values Explored |
|---|---|
| Network depth | 2 – 5 hidden layers |
| Neurons per layer | 32, 64, 128, 256 |
| Activation function | ReLU |
| Optimiser | Adam |
| Learning rate | 0.001 – 0.0001 |
| Regularisation | Dropout, L2 |
| Batch size | 32, 64, 128 |
| Early stopping | Patience 10 – 30 epochs |

Each model was evaluated on:
- **Validation Loss (MSE)** — Mean Squared Error on held-out data
- **Validation MAE (MW)** — how many megawatts off the prediction is on average
- **Actual vs Predicted scatter plot** — visual generalisation check

---

## 🔄 Pipeline

```
Raw CSV → Drop NaN → Feature / Target Split
       → Train / Validation / Test Split (60/20/20)
       → StandardScaler normalisation
       → Model training (500 epochs, silent)
       → Loss & MAE plots
       → Actual vs Predicted scatter
       → Results summary table
```

---

## 🛠 Tech Stack

| Tool | Purpose |
|---|---|
| Python | Core language |
| TensorFlow / Keras | Neural network building & training |
| Pandas | Data loading and manipulation |
| NumPy | Numerical operations |
| Scikit-learn | Train/test split, StandardScaler |
| Matplotlib | Loss curves, MAE plots, scatter plots |
| Jupyter Notebook | Development environment |

---

## 🚀 How to Run

**1. Clone the repo**
```bash
git clone https://github.com/erskineshikonele/eskom-demand-forecasting.git
cd eskom-demand-forecasting
```

**2. Install dependencies**
```bash
pip install pandas numpy tensorflow scikit-learn matplotlib jupyter
```

**3. Launch the notebook**
```bash
jupyter notebook 218182406_SHIKONELE_EB_EIARI4A_PRACT_ASSIGN_2.ipynb
```

**4. Run all cells** — training is silent (`verbose=0`), plots appear after each model.

---

## 📁 Repository Structure

```
eskom-demand-forecasting/
├── 218182406_SHIKONELE_EB_EIARI4A_PRACT_ASSIGN_2.ipynb   # Main notebook
├── ESK2033.csv                                             # Eskom dataset
└── README.md
```

---

## ⚠️ Disclaimer

This project is for academic purposes only. The dataset is used strictly for educational machine learning research as part of the EIARI4A Artificial Intelligence module at Vaal University of Technology.

---

## 📄 Licence

MIT — free to use with attribution.
