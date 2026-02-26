
# Sistem Prediksi Diagnosis Diabetes Mellitus dengan SMOTE, AdaBoost, dan XGBoost

## 📌 Introduction

Proyek ini merupakan implementasi sistem machine learning untuk **prediksi diagnosis Diabetes Mellitus (DM)** berdasarkan data klinis dan laboratorium pasien.  

Model dikembangkan menggunakan beberapa skenario eksperimen, termasuk:

- Model tanpa penanganan imbalance
- Model dengan teknik oversampling **SMOTE**
- Model dengan tuning hyperparameter
- Perbandingan algoritma **AdaBoost** dan **XGBoost**

Selain notebook analisis, proyek ini juga menyediakan **aplikasi web berbasis Streamlit** untuk melakukan prediksi diagnosis secara interaktif.

---

## 📂 Table of Contents

- [Project Structure](#-project-structure)
- [Dataset Overview](#-dataset-overview)
- [Methodology](#-methodology)
- [Installation](#-installation)
- [Usage](#-usage)
- [Features](#-features)
- [Dependencies](#-dependencies)
- [Configuration](#-configuration)
- [Model Evaluation](#-model-evaluation)
- [Examples](#-examples)
- [Troubleshooting](#-troubleshooting)
- [Contributors](#-contributors)
- [License](#-license)

---

## 📁 Project Structure


---

## 📊 Dataset Overview

Dataset terdiri dari:

- **200 baris data**
- **9 fitur klinis**
- Target: `DX` (Diagnosis)
  - `0` → NON DM
  - `1` → DM

### 🔎 Fitur yang Digunakan

- Umur
- JK (Jenis Kelamin)
- IMT (Indeks Massa Tubuh)
- Lingkar Perut
- Tekanan Darah Sistolik
- Tekanan Darah Diastolik
- Hba1c
- GDPuasa (Gula Darah Puasa)
- GD2PP (Gula Darah 2 Jam PP)

---

## ⚙️ Methodology

### 1️⃣ Exploratory Data Analysis (EDA)
- Pemeriksaan tipe data
- Identifikasi missing values
- Konversi kolom `Hba1c` dari string ke float
- Statistik deskriptif

### 2️⃣ Data Preprocessing
- Encoding variabel kategori (`JK`)
- Train-test split (80:20) dengan `stratify`
- Normalisasi fitur numerik menggunakan `StandardScaler`

### 3️⃣ Handling Imbalanced Data
Menggunakan:
- **SMOTE (Synthetic Minority Oversampling Technique)**

Dilakukan hanya pada data training untuk mencegah data leakage.

### 4️⃣ Model Training
Beberapa skenario yang diuji:

1. AdaBoost (Original)
2. AdaBoost + SMOTE
3. XGBoost (Original)
4. XGBoost + SMOTE
5. AdaBoost + Hyperparameter Tuning

### 5️⃣ Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-Score
- Cross-Validation Accuracy
- Confusion Matrix

---

## 💻 Installation

### 1️⃣ Clone Repository

```bash
git clone https://github.com/username/diabetes-prediction.git
cd diabetes-prediction
