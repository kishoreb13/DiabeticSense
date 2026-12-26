# 🩺 DiabeticSense
### THE MIND & METABOLIC WELLNESS PROJECT

🌐 **Live Demo:** [Open DiabeticSense](https://diabeticsense.onrender.com)

💻 **GitHub Repository:** [View Source Code](https://github.com/kishoreb13/DiabeticSense)

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&height=260&text=DiabeticSense&fontSize=64&fontColor=315B4B&fontAlignY=39&desc=WHERE%20METABOLIC%20HEALTH%20MEETS%20MENTAL%20WELLNESS&descSize=14&descColor=795B78&descAlignY=61&animation=fadeIn&color=0:FFF3E8,45:E2F2E9,75:EAE5F8,100:FFF0E8" width="100%" />
</p>

<p align="center">
  <strong>A GRU-based multimodal framework for glucose forecasting, health-risk pattern monitoring and lifestyle-aware insights.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PYTHON-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/FLASK-365B50?style=flat-square&logo=flask&logoColor=white"/>
  <img src="https://img.shields.io/badge/TENSORFLOW-FF9B55?style=flat-square&logo=tensorflow&logoColor=white"/>
  <img src="https://img.shields.io/badge/KERAS-C75B72?style=flat-square&logo=keras&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQLITE-647FA5?style=flat-square&logo=sqlite&logoColor=white"/>
</p>

<p align="center">
  <em>Understanding the numbers. Exploring the patterns. Supporting better health awareness.</em>
</p>

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&height=4&color=0:78A991,50:B8A3D5,100:E8A98B" width="100%"/>
</p>

## 01 — A MORE CONNECTED VIEW OF HEALTH

### Diabetes is not just a number on a glucose monitor.

Health is influenced by multiple interconnected dimensions. Glucose measurements, daily habits, emotional wellbeing and clinical indicators can all provide different pieces of information.

**DiabeticSense** is an academic research and development project exploring how artificial intelligence can bring these dimensions together through predictive modelling and health-data analysis.

At its core, the framework uses a **Gated Recurrent Unit (GRU)** neural network to learn temporal patterns from historical glucose measurements and forecast future glucose behaviour.

It also explores lifestyle-related information, health-risk patterns, explainable insights and what-if analysis.

> **A healthier understanding begins when we look beyond a single measurement.**

---

## 02 — THE FOUR DIMENSIONS OF WELLNESS

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&height=115&text=HEALTH%20IS%20CONNECTED&fontSize=27&fontColor=355E4D&desc=METABOLISM%20%C2%B7%20LIFESTYLE%20%C2%B7%20MIND%20%C2%B7%20CLINICAL%20DATA&descSize=12&descColor=796481&color=0:EFF7EE,50:F1ECFA,100:FFF0E5" width="100%"/>
</p>

<table>
<tr>
<td width="50%" valign="top" align="center">

## 🩸

### METABOLIC WELLNESS

Glucose measurements and historical patterns form the foundation of the forecasting research.

</td>
<td width="50%" valign="top" align="center">

## 🧠

### MENTAL WELLNESS

Stress and mood-related information provide additional context for exploring health patterns.

</td>
</tr>
<tr>
<td width="50%" valign="top" align="center">

## 🌿

### LIFESTYLE WELLNESS

Food intake, physical activity and sleep are considered as lifestyle-related information.

</td>
<td width="50%" valign="top" align="center">

## 🧬

### CLINICAL WELLNESS

Available clinical indicators such as BMI, blood pressure and HbA1c contribute additional health context.

</td>
</tr>
</table>

---

## 03 — THE EXPERIENCE

### Six ways to explore health intelligence.

| AREA | CAPABILITY |
|---|---|
| 📈 **Glucose Forecasting** | GRU-based temporal modelling to forecast future glucose behaviour. |
| 🧠 **Health Risk Monitoring** | Analysis of glucose trends and persistent high-glucose patterns. |
| 🌿 **Lifestyle Analysis** | Consideration of nutrition, physical activity, sleep, stress and mood. |
| 🔍 **Explainable AI** | Exploration of relationships between input features and model outputs. |
| 🧪 **What-if Analysis** | Investigation of potential changes in predicted outcomes under different input scenarios. |
| 📊 **Interactive Dashboard** | Presentation of health information, trends and analytical insights. |

---

## 04 — THE INTELLIGENCE ENGINE

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&height=150&text=GRU&fontSize=65&fontColor=365B4A&desc=GATED%20RECURRENT%20UNIT%20%C2%B7%20TEMPORAL%20LEARNING&descSize=13&descColor=806A8C&color=0:EDF7EC,50:E9EAF8,100:FFF0E6" width="100%"/>
</p>

The forecasting component uses a **Gated Recurrent Unit (GRU)** neural network.

GRU is a recurrent neural network architecture designed to learn temporal dependencies in sequential data.

In DiabeticSense:

- Historical health records are transformed into sequences.
- Input data undergoes preprocessing and normalization.
- The GRU model learns temporal patterns.
- The trained model generates future glucose estimates.
- Forecasts are used for further trend and risk-pattern analysis.

The repository also includes a pre-trained model artifact and associated supporting files where available.

---

## 05 — RESEARCH SNAPSHOT

### Experimental glucose forecasting performance

The accompanying research manuscript reports the following results:

<table>
<tr>
<th>FORECAST HORIZON</th>
<th>MAE</th>
<th>RMSE</th>
</tr>
<tr>
<td>30 minutes</td>
<td><strong>4.33 mg/dL</strong></td>
<td>5.46 mg/dL</td>
</tr>
<tr>
<td>60 minutes</td>
<td><strong>5.06 mg/dL</strong></td>
<td>6.36 mg/dL</td>
</tr>
</table>

### Comparison with persistence baseline

<p align="center">
  <img src="https://img.shields.io/badge/30_MINUTES-20.6%25_LOWER_MAE-6B9B79?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/60_MINUTES-34.2%25_LOWER_MAE-9882B6?style=for-the-badge"/>
</p>

These are experimental results reported in the research manuscript. They are not independent clinical validation results or guarantees of real-world predictive performance.

---

## 06 — THE TECHNOLOGY FOUNDATION

| COMPONENT | TECHNOLOGY |
|---|---|
| Programming | Python |
| Backend | Flask |
| Database | SQLite |
| ORM | Flask-SQLAlchemy |
| Deep Learning | TensorFlow, Keras |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas, NumPy |
| Frontend | HTML, CSS, JavaScript |
| Model Architecture | GRU |

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,flask,tensorflow,sqlite,sklearn,html,css,js&theme=light"/>
</p>

---

## 07 — INSIDE THE PROJECT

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

<sub>Illustrative overview of the main project components. Some local datasets, databases, model weights and development files may be excluded from version control.</sub>

---

## 08 — GET STARTED

### Set up your research environment.

**Prerequisites:** Python, pip and Git.

**01 — Clone the repository**

```bash
git clone https://github.com/kishoreb13/DiabeticSense.git
```

**02 — Navigate to the project**

```bash
cd DiabeticSense
```

**03 — Create a virtual environment**

```bash
python -m venv .venv
```

**04 — Activate on Windows**

```powershell
.venv\Scripts\activate
```

**05 — Install dependencies**

```bash
pip install -r requirements.txt
```

**06 — Run the application**

Follow the project's existing environment configuration and application startup instructions.

---

## 09 — THE FUTURE OF THE RESEARCH

### Beyond forecasting.

Potential future research and development directions:

- Evaluation on larger and more diverse datasets.
- Improved multimodal feature integration.
- Further investigation of explainability methods.
- Evaluation of forecasting robustness across different prediction horizons.
- Exploration of personalized health-monitoring approaches.
- Further study of the relationship between lifestyle, stress, mood and glucose patterns.

---

## 10 — RESPONSIBLE RESEARCH

DiabeticSense is an experimental academic framework.

- Forecasting performance depends on the quality and availability of input data.
- Model explanations indicate learned associations and do not establish causation.
- Early-warning indicators are intended for monitoring and are not clinical thresholds.
- Experimental results do not establish clinical effectiveness or medical suitability.

**DiabeticSense is not a substitute for professional medical advice, diagnosis or treatment.**

---

## 11 — THE CREATOR

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&height=130&text=KISHORE%20B&fontSize=38&fontColor=365B4D&desc=PROJECT%20MAINTAINER%20%C2%B7%20RESEARCH%20%26%20DEVELOPMENT&descSize=12&descColor=806A8C&color=0:EFF7EE,50:F0EBFA,100:FFF0E5" width="100%"/>
</p>

<p align="center">
  <strong>Dayananda Sagar Academy of Technology and Management</strong>
  <br/>
  📧 <a href="mailto:kishorebq1@gmail.com">kishorebq1@gmail.com</a>
</p>

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=170&section=footer&color=0:FFF0E5,50:E9EAF8,100:DFEFE4&text=HEALTH%20IS%20MORE%20THAN%20A%20NUMBER.&fontSize=20&fontColor=365B4D&fontAlignY=55&desc=DiabeticSense%20%C2%B7%20Where%20metabolic%20health%20meets%20mental%20wellness.&descSize=11&descColor=796481&descAlignY=73" width="100%"/>
</p>

<p align="center">
  <strong>UNDERSTANDING GLUCOSE. EXPLORING WELLNESS. ADVANCING HEALTH INTELLIGENCE.</strong>
</p>

---

**LICENSE**

This repository is distributed under a custom **Proprietary Research and Development License**. Please refer to the [`LICENSE`](LICENSE) file for the applicable terms and permissions.
