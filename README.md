# DIABETICSENSE
### THE GLUCOSE ATLAS / VOL. 01

<p align="center">
  <br/>
  <sub>AN EXPERIMENT IN PREDICTIVE HEALTH INTELLIGENCE</sub>
  <br/><br/>
  <strong>
    <samp>READING THE SIGNALS BEHIND GLUCOSE.</samp>
  </strong>
  <br/><br/>
  <em>A multimodal, GRU-based framework for glucose forecasting and health-risk pattern monitoring.</em>
  <br/><br/>
  <code>RESEARCH SERIES · ARTIFICIAL INTELLIGENCE · DIGITAL HEALTH</code>
  <br/><br/>
</p>

---

<pre>
  D S  /  0 0 1

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  RESEARCH NOTE

  Can a sequence of health measurements
  reveal what may happen next?

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  SUBJECT       Glucose forecasting
  METHOD        Temporal learning
  MODEL         Gated Recurrent Unit (GRU)
  FRAMEWORK     Multimodal health information
  APPLICATION   Predictive health monitoring

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
</pre>

> **A reading is a moment. A pattern is a story.**
>
> DiabeticSense explores the space between the two.

---

# 01 / THE OBSERVATION

## The human body produces signals. Data helps us study them.

Glucose measurements are not isolated numbers. They form sequences that can be studied over time.

DiabeticSense is an academic research and development project exploring how machine learning can interpret historical glucose measurements alongside lifestyle and health-related information.

Its central research direction is temporal: using a **Gated Recurrent Unit (GRU)** network to learn patterns from historical health records and forecast future glucose behaviour.

The framework brings together predictive modelling, trend analysis, health-risk pattern monitoring, explainable insights and what-if exploration.

### THE CENTRAL QUESTION

*Can historical patterns, combined with contextual health information, help us better understand future glucose behaviour?*

That question is the starting point of DiabeticSense.

---

# 02 / THE RESEARCH EXHIBITS

### Six areas of investigation

<table>
<tr>
<td width="50%" valign="top">

<sub>EXHIBIT A / 01</sub>

## 01. Forecast

**Glucose prediction**

GRU-based temporal modelling to forecast future glucose behaviour using historical measurements.

</td>
<td width="50%" valign="top">

<sub>EXHIBIT B / 02</sub>

## 02. Observe

**Risk-pattern monitoring**

Analysis of glucose trends and persistent high-glucose patterns for health awareness.

</td>
</tr>
<tr>
<td valign="top">

<sub>EXHIBIT C / 03</sub>

## 03. Context

**Lifestyle intelligence**

Exploration of food intake, physical activity, sleep, stress and mood-related information.

</td>
<td valign="top">

<sub>EXHIBIT D / 04</sub>

## 04. Interpret

**Explainable AI**

Exploring relationships between input features and model outputs to make predictions easier to understand.

</td>
</tr>
<tr>
<td valign="top">

<sub>EXHIBIT E / 05</sub>

## 05. Experiment

**What-if analysis**

Investigating how different input scenarios may influence predicted outcomes.

</td>
<td valign="top">

<sub>EXHIBIT F / 06</sub>

## 06. Discover

**Interactive dashboard**

Presenting health information, glucose trends and analytical insights in one interface.

</td>
</tr>
</table>

---

# 03 / THE SIGNAL COLLECTION

## Health is multidimensional.

DiabeticSense explores four broad categories of health-related information.

| SIGNAL FAMILY | VARIABLES UNDER CONSIDERATION |
|---|---|
| **01 — Metabolic** | Historical glucose measurements and trends |
| **02 — Behavioural** | Food intake, physical activity and sleep |
| **03 — Psychological** | Stress and mood-related information |
| **04 — Clinical** | BMI, blood pressure, HbA1c and other available health measurements |

<sub>These represent the data dimensions considered by the framework, not a claim that every variable is available in every model input.</sub>

---

# 04 / THE MODEL NOTEBOOK

## Inside the GRU.

<sub>MODEL PROFILE / TEMPORAL LEARNING</sub>

# GRU
### GATED RECURRENT UNIT

The core forecasting component uses a Gated Recurrent Unit neural network.

GRU is a recurrent neural network architecture designed to learn dependencies across sequential data. Its gating mechanism helps the model retain and update relevant information as it processes a sequence.

Within DiabeticSense, historical health records are transformed into sequences and used to learn relationships between previous measurements and future glucose behaviour.

### MODEL CHARACTERISTICS

| PROPERTY | DESCRIPTION |
|---|---|
| Architecture | Recurrent Neural Network |
| Model | Gated Recurrent Unit |
| Learning domain | Sequential / temporal data |
| Main task | Glucose forecasting |
| Input context | Historical health information |
| Output | Future glucose estimates |

The repository also includes a pre-trained model artifact and associated supporting files where available.

---

# 05 / THE RESULTS ARCHIVE

## Two horizons. Four measurements. One research comparison.

<sub>EXPERIMENTAL RESULTS / REPORTED IN ACCOMPANYING RESEARCH MANUSCRIPT</sub>

<table>
<tr>
<td colspan="2" align="center">
<h2>30 MINUTES</h2>
<sub>FORECAST HORIZON</sub>
</td>
<td colspan="2" align="center">
<h2>60 MINUTES</h2>
<sub>FORECAST HORIZON</sub>
</td>
</tr>
<tr>
<td align="center">
<h2>4.33</h2>
<sub>MAE · mg/dL</sub>
</td>
<td align="center">
<h2>5.46</h2>
<sub>RMSE · mg/dL</sub>
</td>
<td align="center">
<h2>5.06</h2>
<sub>MAE · mg/dL</sub>
</td>
<td align="center">
<h2>6.36</h2>
<sub>RMSE · mg/dL</sub>
</td>
</tr>
</table>

### Comparison against persistence baseline

| FORECAST HORIZON | REPORTED MAE IMPROVEMENT |
|---|---:|
| 30 minutes | **20.6% lower MAE** |
| 60 minutes | **34.2% lower MAE** |

**Reading the results**

The accompanying research manuscript reports lower MAE values than the persistence baseline at both evaluated forecast horizons.

These are experimental research results, not independent clinical validation, and they do not guarantee real-world predictive performance.

---

# 06 / THE DIGITAL LABORATORY

## The engineering behind the research.

<sub>TECHNOLOGY INVENTORY / IMPLEMENTATION STACK</sub>

| DOMAIN | TECHNOLOGY |
|---|---|
| Core language | Python |
| Web application | Flask |
| Neural network framework | TensorFlow |
| Model development | Keras |
| Database | SQLite |
| ORM | Flask-SQLAlchemy |
| Machine learning | Scikit-learn |
| Data manipulation | Pandas |
| Numerical computation | NumPy |
| Interface | HTML · CSS · JavaScript |
| Model architecture | GRU |

### THE TOOLKIT

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,flask,tensorflow,sqlite,sklearn,html,css,js&theme=light" />
</p>

---

# 07 / THE REPOSITORY SPECIMEN

<sub>PROJECT DIRECTORY / COMPONENT INDEX</sub>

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

<sub>Repository structure based on the supplied project overview. Some local datasets, databases, model weights and development files may be excluded from version control.</sub>

---

# 08 / REPRODUCING THE EXPERIMENT

## Enter the environment.

<sub>LOCAL DEVELOPMENT / SETUP NOTES</sub>

**Requirements**

Python · pip · Git

**01 — Retrieve the source**

```bash
git clone https://github.com/kishoreb13/DiabeticSense.git
```

**02 — Open the project**

```bash
cd DiabeticSense
```

**03 — Create an isolated environment**

```bash
python -m venv .venv
```

**04 — Activate on Windows**

```powershell
.venv\Scripts\activate
```

**05 — Install the dependencies**

```bash
pip install -r requirements.txt
```

**06 — Start the application**

Follow the project's existing environment configuration and application startup instructions.

---

# 09 / THE RESEARCH FRONTIER

## Questions still worth exploring.

The current framework provides a foundation for further investigation. Potential research directions include:

- **Dataset diversity:** Evaluation using larger and more diverse datasets.
- **Multimodal learning:** Improved integration of different health-related features.
- **Interpretability:** Further investigation of explainability methods.
- **Forecast robustness:** Evaluation across different prediction horizons.
- **Personalization:** Exploration of individualized health-monitoring approaches.

<pre>
  OPEN RESEARCH QUESTIONS

  ┌────────────────────────────────────────────┐
  │  How stable are predictions across users?  │
  │  How do contextual features contribute?    │
  │  How can uncertainty be communicated?      │
  │  How well does the model generalize?       │
  └────────────────────────────────────────────┘
</pre>

---

# 10 / RESEARCH BOUNDARIES

DiabeticSense is an experimental academic framework.

- Forecasting performance depends on the quality and availability of input data.
- Model explanations indicate learned associations, not causation.
- Early-warning indicators are intended for monitoring and are not clinical thresholds.
- Experimental results do not establish clinical effectiveness or medical suitability.

**This project is not a medical device and should not be used as a substitute for professional medical advice, diagnosis or treatment.**

---

# 11 / THE AUTHOR'S NOTE

<sub>PROJECT MAINTAINER / RESEARCH & DEVELOPMENT</sub>

## KISHORE B

**Dayananda Sagar Academy of Technology and Management**

[✉ Contact the maintainer](mailto:kishorebq1@gmail.com)

---

<pre>
  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

       D I A B E T I C S E N S E

       THE GLUCOSE ATLAS · VOL. 01

       DATA IS THE SIGNAL.
       INTELLIGENCE IS THE INTERPRETATION.

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
</pre>

<p align="center">
  <sub>AN ACADEMIC EXPLORATION OF AI-POWERED HEALTH INTELLIGENCE.</sub>
  <br/>
  <strong>END OF RESEARCH NOTE / DS-001</strong>
</p>

**LICENSE**

This repository is distributed under a custom **Proprietary Research and Development License**. Please refer to the [`LICENSE`](LICENSE) file for the applicable terms and permissions.
