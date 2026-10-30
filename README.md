# 🩺 DiabeticSense

<p align="center">
  <strong>AI-Powered Glucose Forecasting & Health Risk Monitoring</strong>
  <br>
  A GRU-Based Multimodal Framework for Early-Warning Diabetes and Health Risk Monitoring
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow">
  <img src="https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white" alt="Keras">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite">
</p>

<p align="center">
  <em>Transforming health data into meaningful predictive insights.</em>
</p>

---

## 🔬 Project Overview

**DiabeticSense** is an academic research and development project exploring the application of artificial intelligence and machine learning to diabetes-related health monitoring.

The framework combines historical glucose measurements with lifestyle and health-related information to learn temporal patterns and forecast future glucose behaviour using a **Gated Recurrent Unit (GRU)** neural network.

It aims to support health awareness through glucose trend analysis, early-warning pattern monitoring, explainable insights, and what-if intervention analysis.

## ⚡ Key Features

<table>
  <tr>
    <td width="50%">
      <h3>📈 Glucose Forecasting</h3>
      GRU-based temporal modelling to forecast future glucose behaviour.
    </td>
    <td width="50%">
      <h3>🧠 Health Risk Monitoring</h3>
      Analysis of glucose trends and persistent high-glucose patterns.
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>🥗 Lifestyle Analysis</h3>
      Consideration of food intake, physical activity, sleep, stress, and mood.
    </td>
    <td width="50%">
      <h3>🔍 Explainable AI</h3>
      Insights into relationships between input features and model outputs.
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>🧪 What-if Analysis</h3>
      Exploration of potential changes in predicted outcomes under different input scenarios.
    </td>
    <td width="50%">
      <h3>📊 Interactive Dashboard</h3>
      Presentation of health information, trends, and analytical insights.
    </td>
  </tr>
</table>

## 🏗️ System Architecture

The research framework follows a multimodal temporal-learning workflow:

```mermaid
flowchart TD
    A[Multimodal Health Data] --> B[Data Preprocessing]
    B --> C[Normalization and Sequence Construction]
    C --> D[GRU-Based Learning Model]
    D --> E[Glucose Forecasting]
    E --> F[Trend and Risk Pattern Analysis]
    F --> G[Explainable Insights]
    F --> H[What-if Analysis]
    G --> I[Health Monitoring Dashboard]
    H --> I
```

### Data Dimensions

The framework considers multiple categories of health-related information:

- **Glucose:** Historical glucose measurements and trends.
- **Lifestyle:** Food intake, physical activity, and sleep.
- **Mental Wellness:** Stress and mood-related information.
- **Clinical Parameters:** Selected indicators such as BMI, blood pressure, HbA1c, and other available health measurements.

## 🧠 AI Model

The core forecasting component uses a **Gated Recurrent Unit (GRU)** network.

GRU is a recurrent neural network architecture designed to learn temporal dependencies in sequential data. In DiabeticSense, historical health records are transformed into sequences to model relationships between past health patterns and future glucose behaviour.

The repository also includes a pre-trained model artifact and associated supporting files where available.

## 📊 Research Performance

The accompanying research manuscript reports the following forecasting results:

| Forecast Horizon | MAE | RMSE |
|---|---:|---:|
| 30 minutes | 4.33 mg/dL | 5.46 mg/dL |
| 60 minutes | 5.06 mg/dL | 6.36 mg/dL |

### Comparison with Persistence Baseline

- Approximately **20.6% lower MAE** at the 30-minute forecast horizon.
- Approximately **34.2% lower MAE** at the 60-minute forecast horizon.

<sub>Note: These are experimental results reported in the research manuscript. They are not independent clinical validation results or guarantees of real-world predictive performance.</sub>

## 🛠️ Technology Stack

| Component | Technologies |
|---|---|
| Programming Language | Python |
| Backend Framework | Flask |
| Database | SQLite |
| ORM | Flask-SQLAlchemy |
| Deep Learning | TensorFlow, Keras |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas, NumPy |
| Frontend | HTML, CSS, JavaScript |
| Model Architecture | GRU |

## 📁 Repository Structure

```text
DiabeticSense/
│
├── ai/
│   ├── artifacts/
│   ├── anomaly_engine.py
│   ├── glucose_engine.py
│   ├── model.py
│   ├── model_service.py
│   ├── nutrition_engine.py
│   ├── preprocessor.py
│   └── train.py
│
├── data/
├── static/
├── templates/
│
├── app.py
├── requirements.txt
├── schema.json
├── .gitignore
├── LICENSE
└── README.md
```

<sub>Illustrative overview of the main project components. Some local data, databases, model weights, and development files may be excluded from version control.</sub>

## 🚀 Getting Started

### Prerequisites

- Python
- pip
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/kishoreb13/DiabeticSense.git
```

### 2. Navigate to the Project Directory

```bash
cd DiabeticSense
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the Application

Follow the project's existing environment configuration and application startup instructions.

## 🔬 Research Scope and Limitations

DiabeticSense is an experimental academic framework.

- Forecasting performance depends on the quality and availability of input data.
- Model explanations indicate learned associations and do not establish causation.
- Early-warning indicators are intended for monitoring and are not clinical thresholds.
- Experimental results do not establish clinical effectiveness or medical suitability.

## 📌 Future Scope

Potential directions for further research and development include:

- Evaluation on larger and more diverse datasets.
- Improved multimodal feature integration.
- Further investigation of explainability methods.
- Evaluation of forecasting robustness across different prediction horizons.
- Exploration of personalized health-monitoring approaches.

## 👨‍💻 Project Maintainer

**Kishore B**

Dayananda Sagar Academy of Technology and Management

📧 [kishorebq1@gmail.com](mailto:kishorebq1@gmail.com)

## 📜 License

This repository is distributed under a custom **Proprietary Research and Development License**.

Please refer to the [`LICENSE`](LICENSE) file for the applicable terms and permissions.

---

<p align="center">
  <strong>DiabeticSense</strong>
  <br>
  <em>AI-driven insights for smarter health monitoring.</em>
</p>
