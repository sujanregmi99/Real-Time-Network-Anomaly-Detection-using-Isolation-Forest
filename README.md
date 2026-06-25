# Real-Time Network Anomaly Detection using Isolation Forest

## 📌 Overview

This project implements a network anomaly detection system using the **Isolation Forest** algorithm on the **CIC-IDS2017** dataset.

The objective is to learn normal network behavior and identify suspicious traffic such as attacks, scans, and abnormal communication patterns.

---

## 🚀 Features

* Network traffic preprocessing and cleaning
* Handling missing and infinite values
* Training an Isolation Forest model on normal traffic
* Detecting anomalous network flows
* Performance evaluation using classification metrics
* Visualization using confusion matrix and anomaly counts

---

## 🛠️ Tech Stack

* Python
* Pandas
* NumPy
* Scikit-Learn
* Matplotlib
* Seaborn

---

## 📂 Dataset

Dataset used:
**CIC-IDS2017**

The dataset contains both normal and malicious network traffic, including:

* Port Scans
* DDoS Attacks
* Botnet Traffic
* Web Attacks
* DoS Attacks

---

## ⚙️ Methodology

### 1. Data Preprocessing

* Remove extra spaces from column names
* Handle missing and infinite values
* Select relevant network traffic features

### 2. Training

The model is trained only on **BENIGN** traffic to learn normal behavior.

### 3. Testing

The test set contains both:

* Normal traffic
* Attack traffic

### 4. Anomaly Detection

Isolation Forest predicts:

* `1` → Normal Traffic
* `-1` → Anomaly

### 5. Evaluation

* Classification Report
* Confusion Matrix
* Number of anomalies detected

---

## 📊 Features Used

* Flow Duration
* Total Forward Packets
* Total Backward Packets
* Flow Bytes/s
* Flow Packets/s
* SYN Flag Count
* ACK Flag Count
* Packet Length Mean
* Packet Length Std

---

## 📈 Sample Workflow

Dataset
↓
Preprocessing
↓
Train on BENIGN Traffic
↓
Isolation Forest Model
↓
Predict Anomalies
↓
Generate Alerts and Visualizations

---

## 🎯 Future Improvements

* Real-time packet capture using PyShark or Scapy
* Dashboard for monitoring suspicious traffic
* Integration with SDR-based wireless spectrum monitoring
* Automatic alert generation and logging
* Device trust verification and isolation mechanisms

---

## 🧠 Key Concepts Learned

* Unsupervised Learning
* Anomaly Detection
* Network Traffic Analysis
* Cybersecurity Data Processing
* Machine Learning for Intrusion Detection

---
