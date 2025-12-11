# 🧠 Dream EEG – Nightmare & Emotion Detection System

This repository contains an end-to-end AI pipeline for analyzing EEG (electroencephalogram) brainwave signals to detect emotional states and nightmares during sleep. The system performs signal processing, feature extraction, model training using deep learning and gradient boosting models, and provides a deployable interface for inference.

Dataset used in this project:
http://www.deeddataset.com//download#/description

---

## 📌 Project Overview

Dream EEG is designed to:

• Extract meaningful temporal and spectral features from raw EEG signals  
• Train multiple ML/DL models for emotion and nightmare detection  
• Build a high-performing stacked ensemble classifier  
• Provide inference tools via Flask backend and HTML UI  

This project supports research in sleep analysis, affective computing, mental health monitoring, and brain–computer interfaces.

---

## 🚀 Features

• EEG preprocessing and cleaning  
• Power spectral density (PSD) extraction using Welch’s method  
• Statistical feature extraction (mean, variance, skewness, kurtosis)  
• Frequency band power computation (Delta, Theta, Alpha, Beta, Gamma)  
• Deep learning model (DNN)  
• Boosting models (LightGBM, XGBoost)  
• Stacked ensemble classifier achieving 92.5% accuracy  
• Flask web interface for real-time prediction  

---

## 📁 Project Structure

    dream-eeg-nightmare-detection/
        data/
        │──Extracted_EEG_Features
       notebooks/
       │──oneirology-using-dream-dataset.ipynb
       models/
       │── EEG_Emotion_DNN_Model.h5
       │── EEG_Emotion_LightGBM_Model.pkl
       │── EEG_Emotion_Stacked_Ensemble.pkl
       │── EEG_Emotion_XGBoost_Model.pkl
       │── label_encoder.pkl
       │── scaler.pkl

   
    requirements.txt
    README.md

---

## 🧠 Dataset Description

The dataset must be downloaded from the official source:
http://www.deeddataset.com//download#/description

It contains:

• Raw EEG recordings in .mat format  
• Multi-channel signals with emotion annotations  
• Dream-related metadata  

Place all downloaded files into:

data/

---

## 🧩 Pipeline Overview

### 1️⃣ Data Loading

Signals are loaded from MATLAB .mat files and parsed channel-wise.

    from scipy.io import loadmat
    data = loadmat("sample.mat")

### 2️⃣ Preprocessing

• Normalization  
• Noise reduction  
• Standardization  

### 3️⃣ Feature Extraction

Welch’s PSD is used to compute frequency-domain energy.

    from scipy.signal import welch
    f, psd = welch(signal, fs=256)

Frequency bands used:

• Delta (0.5–4 Hz)  
• Theta (4–8 Hz)  
• Alpha (8–13 Hz)  
• Beta (13–30 Hz)  
• Gamma (30–50 Hz)

Statistical features:

• Mean  
• Variance  
• Skewness  
• Kurtosis  

### 4️⃣ Model Training

Base learners:

• DNN  
• XGBoost  
• LightGBM  

Ensemble learning:

The stacked model combines predictions from base learners to maximize performance.

---

## 📊 Results

Final performance metrics:

Model              | Accuracy
------------------ | --------
DNN                | ~63%
LightGBM           | ~90.5%
XGBoost            | ~91%
Stacked Ensemble   | **92.5%**

Confusion matrices and detailed reports are generated during evaluation.


---


---

## 📌 Future Enhancements

• Add real-time EEG stream processing  
• Deploy as a cloud-based API  
• Add LSTM/CNN-LSTM sequence models  
• Provide full UI through Gradio  

---

## 🙌 Acknowledgements

This project is inspired by research in sleep science, dream analysis, emotional neuroscience, and affective computing.

---

## 👩‍💻 Author

**Keya Bandarkar**  
B.Tech Artificial Intelligence & Data Science  
GitHub: https://github.com/keya-bandarkar

---

## 📄 License

Distributed under the MIT License.
