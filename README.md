<div align="center">

# 🫀 AI Disease Prediction Dashboard

### Real-time vital sign analysis powered by Machine Learning

![Python](https://img.shields.io/badge/Python-3.10+-18181B?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-18181B?style=for-the-badge&logo=streamlit&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-18181B?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-18181B?style=for-the-badge&logo=dependabot&logoColor=white)

</div>

---

## 📖 Overview

An interactive AI health diagnostics dashboard built with **Python** and **Streamlit**. It takes four core physiological vitals through real-time sliders and runs a pre-trained machine learning model (`dp.pkl`) to instantly generate a predicted condition alongside a structured vitals summary.

---

## 📸 Dashboard Preview

<p align="center">
  <img src="demo%20photo.png" alt="AI Disease Prediction Dashboard" width="100%" />
</p>

---

## ✨ Key Features

* **⚡ Interactive Patient Portal:** Wide-layout dashboard with a dedicated `Patient Portal` sidebar and responsive two-column sliders for adjusting vitals on the fly.
* **📊 Instant Diagnostic Report:** Generates an animated **Predicted Condition** card paired with a 4-column **Vitals Summary** metric breakdown.
* **🧠 Cached Model Inference:** Uses Streamlit's `@st.cache_resource` to load `dp.pkl` once into memory for fast, lag-free predictions.
* **🛡️ Graceful Error Handling:** Detects missing model files (`dp.pkl`) and runtime issues, displaying clear alerts directly in the interface.

---

## 📋 Input Parameters

| Category | Vital Sign | Range | Unit |
| :--- | :--- | :---: | :---: |
| **Demographics & Core Vitals** | Age | `1 – 100` | Years |
| **Demographics & Core Vitals** | Body Temperature | `35.0 – 42.0` | °C |
| **Cardiovascular & Respiratory** | Heart Rate | `40 – 200` | BPM |
| **Cardiovascular & Respiratory** | Oxygen Saturation (SpO2) | `70 – 100` | % |

---

## ⚠️ Medical Disclaimer

> [!CAUTION]
> This AI tool is for educational purposes only and does not replace professional medical advice, diagnosis, or treatment.
