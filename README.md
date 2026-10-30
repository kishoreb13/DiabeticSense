# DiabeticSense
### A GRU-Based Multimodal Framework for Early-Warning Diabetes and Health Risk Monitoring

DiabeticSense is an academic research and development project exploring multimodal health monitoring and AI-based glucose forecasting. It combines longitudinal glucose measurements with lifestyle and health-related information to identify changing glucose patterns and provide early-warning insights.

The framework uses a Gated Recurrent Unit (GRU) network to learn temporal patterns from health records and forecast future glucose behaviour.

> **Research and medical disclaimer:** DiabeticSense is intended for academic research, educational use, and health monitoring. It is not a medical device and must not be used as a substitute for professional medical advice, diagnosis, or treatment.

## Overview

DiabeticSense explores how machine learning can support more comprehensive diabetes-related health monitoring by considering multiple aspects of an individual's health history.

The framework considers information such as:

- Glucose measurements and historical trends
- Food intake and physical activity
- Sleep patterns and stress levels
- Mood and mental-wellness indicators
- Selected clinical parameters, when available

These inputs are processed into temporal sequences and used by a GRU-based model to learn patterns associated with future glucose behaviour.

## Key Features

- **Health Data Management:** Manage user health records and related information.
- **Glucose Forecasting:** GRU-based forecasting of future glucose trends.
- **Diabetes Risk Monitoring:** Analyse glucose patterns and selected health indicators.
- **Lifestyle Analysis:** Consider food intake, physical activity, sleep, stress, and mood.
- **Trend Analysis:** Identify changing and persistent glucose patterns.
- **Mental Wellness Monitoring:** Incorporate stress and mood-related information.
- **Explainable AI:** Provide insights into relationships between input features and model outputs.
- **What-if Analysis:** Explore potential changes in predicted outcomes under different input scenarios.
- **Dashboard:** Present health information and analytical insights through a web interface.

## Technical Stack

| Category | Technologies |
|---|---|
| Backend | Python, Flask |
| Database | SQLite, Flask-SQLAlchemy |
| Machine Learning | TensorFlow, Keras |
| Data Processing | Pandas, NumPy, Scikit-learn |
| Frontend | HTML, CSS, JavaScript |
| Model Architecture | Gated Recurrent Unit (GRU) |

## AI Model and Research Approach

The central forecasting component uses a GRU-based recurrent neural network to learn temporal relationships in historical health records.

The research workflow consists of:

1. Multimodal health data collection.
2. Data preprocessing and normalization.
3. Temporal sequence construction.
4. GRU-based glucose forecasting.
5. Glucose trend and risk-pattern analysis.
6. Presentation of monitoring insights through the dashboard.

The framework also explores explainability and what-if analysis to make model outputs easier to interpret.

## Research Results

The accompanying research paper reports the following glucose forecasting results:

| Forecast Horizon | MAE | RMSE |
|---|---:|---:|
| 30 minutes | 4.33 mg/dL | 5.46 mg/dL |
| 60 minutes | 5.06 mg/dL | 6.36 mg/dL |

The paper also reports improvements over a persistence baseline:

- Approximately 20.6% lower MAE at 30 minutes.
- Approximately 34.2% lower MAE at 60 minutes.

These are results reported in the research manuscript; they should not be interpreted as evidence of clinical validation or guaranteed real-world performance.

## Repository Structure

```text
DiabeticSense/
├── ai/
│   ├── artifacts/
│   ├── anomaly_engine.py
│   ├── glucose_engine.py
│   ├── model.py
│   ├── model_service.py
│   ├── nutrition_engine.py
│   ├── preprocessor.py
│   └── train.py
├── static/
├── templates/
├── app.py
├── requirements.txt
├── schema.json
├── .gitignore
├── LICENSE
└── README.md
```

*Note: This is a representative overview of the main project components. Some local data, model-weight, database, and development files may be excluded from version control.*

## Getting Started

### Prerequisites

- Python
- pip
- Git

### Clone the Repository

```bash
git clone https://github.com/kishoreb13/DiabeticSense.git
cd DiabeticSense
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

The compatible Python version, model-artifact requirements, and application startup procedure should be followed according to the project's environment and configuration.

## Research Scope and Limitations

DiabeticSense is an experimental research framework. Its predictions and monitoring indicators are intended to support awareness and further investigation.

- Predictions depend on the quality and availability of input data.
- Explainable AI outputs indicate learned associations, not necessarily causal relationships.
- Early-warning indicators are monitoring outputs, not clinical thresholds.
- The reported experimental results do not establish clinical effectiveness.

## Research Manuscript

**Title:** DiabeticSense: A GRU-Based Multimodal Framework for Early-Warning Diabetes and Health Risk Monitoring

The research manuscript describes the framework, methodology, experimental evaluation, and findings.


**Institution:** Dayananda Sagar Academy of Technology and Management, Bengaluru, Karnataka, India.

## Author Contact

**Kishore B**  
Email: kishorebq1@gmail.com

## License

This repository is distributed under a custom Proprietary Research and Development License. Refer to the [`LICENSE`](LICENSE) file for the applicable terms and permissions.
