# POC-NI-Project-
# 🏥 POC-NI: Point-of-Care Diagnostic Model

### Microcontroller-Based Non-Invasive Monitoring and Preliminary Hemorrhagic Disease Risk Assessment

<p align="center">
  <img src="https://img.shields.io/badge/Domain-Biomedical%20Engineering-blue">
  <img src="https://img.shields.io/badge/Platform-ESP32--S3-green">
  <img src="https://img.shields.io/badge/Communication-LoRa-orange">
  <img src="https://img.shields.io/badge/Application-Flutter-blue">
  <img src="https://img.shields.io/badge/Status-Research%20Prototype-purple">
</p>

---

## 📌 Project Overview

The **Point-of-Care Diagnostic Model (POC-NI)** is a microcontroller-based biomedical monitoring prototype developed for non-invasive acquisition of multiple physiological parameters and preliminary assessment of hemorrhagic disease risk in feverish patients.

The system integrates ECG monitoring, pulse oximetry, thermal imaging, and Near-Infrared (NIR) sensing with an ESP32-S3 microcontroller.

It uses embedded signal processing and a rule-based classification algorithm to assess physiological readings. LoRa communication enables wireless data transmission to a gateway, while a web dashboard and Flutter mobile application provide real-time monitoring.

The project was developed as part of a research internship at **ICMR-RMRIMS, Patna**.

---

## 🎯 Project Objectives

- Develop a portable and non-invasive biomedical monitoring system.
- Acquire multiple physiological parameters using biomedical sensors.
- Monitor ECG, heart rate, SpO2, temperature, and NIR parameters.
- Implement embedded data processing and risk classification.
- Establish long-range wireless communication using LoRa.
- Develop web-based and mobile-based patient monitoring interfaces.

---

## ⚙️ System Architecture

```text
             PATIENT
                |
                v
       BIOMEDICAL SENSORS
                |
    +-----------+-----------+
    |           |           |
   ECG         PPG        Thermal
 AD8232     MAX30102     MLX90640
    |           |           |
    +-----------+-----------+
                |
             NIR Sensor
             AS7265x
                |
                v
           ESP32-S3
                |
       Signal Processing
                |
       Feature Extraction
                |
       ML-Based Classification
                |
          OLED Display
                |
          LoRa RA-02
                |
          ESP32 Gateway
                |
          Wi-Fi / Internet
                |
       +--------+--------+
       |                 |
       v                 v
   Web Dashboard    Flutter App
       |                 |
       +--------+--------+
                |
           Data Storage
