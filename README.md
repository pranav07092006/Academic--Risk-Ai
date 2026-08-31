# 🎓 Academic Risk AI

[![Python](https://img.shields.io/badge/Python-3.12%2B-blue.svg?logo=python&logoColor=white)](https://www.python.org/)
[![Framework](https://img.shields.io/badge/Framework-TensorFlow%20%7C%20XGBoost%20%7C%20Scikit--Learn-orange.svg)](https://scikit-learn.org/)
[![Explainability](https://img.shields.io/badge/XAI-SHAP-success.svg)](https://shap.readthedocs.io/)
[![Status](https://img.shields.io/badge/Status-Active%20Development-brightgreen.svg)]()
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

An intelligent, machine learning-driven system designed for academic institutions to identify, analyze, and predict student academic risk factors early. By combining predictive modeling with explainable AI (XAI), Academic Risk AI empowers educators and counselors to provide timely, personalized interventions.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Project Structure](#-project-structure)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation & Setup](#installation--setup)
  - [Verifying the Setup](#verifying-the-setup)
- [Workflow Pipeline](#-workflow-pipeline)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🌟 Overview

Academic Risk AI leverages data analytics and state-of-the-art machine learning techniques to assess student engagement, assignment submissions, test metrics, and behavioral patterns. The objective is to proactively flag students facing potential academic challenges and provide explainable risk scores indicating underlying contributing factors.

---

## 🚀 Key Features

- **Multi-Factor Risk Prediction**: Ensemble and deep learning models (XGBoost, TensorFlow, Scikit-Learn) to identify students at risk of falling behind.
- **Explainable AI (XAI)**: Integrated with **SHAP** (SHapley Additive exPlanations) to interpret feature importance and provide transparent risk factors.
- **Modular Data Pipeline**: Structured raw and processed data stores for reproducible preprocessing and feature engineering.
- **Full-Stack Ready**: Structured architecture designed to support a dedicated backend API (FastAPI/Flask) and interactive frontend dashboard.
- **Exploratory Analytics**: Jupyter notebook workflows for exploratory data analysis (EDA) and experimental model benchmarking.

---

## 📁 Project Structure

```text
Academic-Risk-AI/
│
├── data/
│   ├── raw/                  # Original immutable raw datasets
│   └── processed/            # Cleaned, standardized, and engineered data
│
├── notebooks/                # Jupyter notebooks for EDA and model experimentation
│
├── models/                   # Serialized model artifacts (.pkl, .h5, etc.)
│
├── src/                      # Core project source code and utilities
│   └── test_setup.py         # Environment verification script
│
├── backend/                  # REST API and serving pipeline
│
├── frontend/                 # Web interface and interactive dashboard
│
├── requirements.txt          # Project dependencies and libraries
└── README.md                 # Project documentation
```

---

## 🛠️ Tech Stack

- **Language**: Python 3.12+
- **Machine Learning & Modeling**:
  - `scikit-learn`: Baseline modeling, preprocessing, and evaluation metrics
  - `xgboost`: High-performance gradient boosted decision trees
  - `tensorflow`: Deep neural network architectures
- **Explainability**:
  - `shap`: Feature attribution and model interpretability
- **Data Manipulation & Visualization**:
  - `pandas`, `numpy`: High-performance data structures and numerical operations
  - `matplotlib`, `seaborn`: Data visualization and statistical graphics
- **Notebooks & Environment**:
  - `jupyter`, `ipykernel`: Interactive exploration and analysis

---

## ⚡ Getting Started

### Prerequisites

Ensure you have **Python 3.12+** installed on your system.

### Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/pranav07092006/Academic--Risk-Ai.git
   cd Academic--Risk-Ai
   ```

2. **Create and activate a virtual environment:**

   - **Windows (PowerShell):**
     ```powershell
     python -m venv venv
     .\venv\Scripts\Activate.ps1
     ```

   - **Linux / macOS:**
     ```bash
     python3 -m venv venv
     source venv/bin/activate
     ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

### Verifying the Setup

Run the verification test script to ensure all core machine learning libraries are loaded properly:

```bash
python src/test_setup.py
```

Expected output:
```text
Project environment is working!
```

---

## 🔄 Workflow Pipeline

```text
[ Raw Student Data ] ➔ [ Data Cleaning & Preprocessing ] ➔ [ Feature Engineering ]
                                                                   │
                                                                   ▼
[ Explainable Insights (SHAP) ] 🠔 [ Model Evaluation ] 🠔 [ Model Training (XGBoost/TF) ]
              │
              ▼
[ Intervention Dashboard & Alert System ]
```

1. **Data Ingestion**: Collect and load academic records, attendance metrics, and assessment scores into `data/raw/`.
2. **Preprocessing**: Handle missing data, encode categorical variables, normalize features, and store ready-to-train datasets in `data/processed/`.
3. **Model Training**: Train predictive classifiers and regression models using `src/` and `notebooks/`.
4. **Interpretability & Evaluation**: Generate SHAP summary plots and risk breakdown factors to understand key risk drivers.
5. **Deployment & Visualization**: Serve predictions via backend endpoints to the frontend dashboard.

---

## 🗺️ Roadmap

- [x] Initial repository structure and dependency setup
- [ ] Exploratory Data Analysis (EDA) on student performance benchmarks
- [ ] Feature engineering and automated preprocessing pipeline
- [ ] Baseline model development (Logistic Regression, Random Forest, XGBoost)
- [ ] Deep learning model experimentation using TensorFlow
- [ ] SHAP model explainability integration
- [ ] REST API backend implementation
- [ ] Interactive frontend user interface for educators

---

## 🤝 Contributing

Contributions are welcome! If you would like to contribute:

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.
