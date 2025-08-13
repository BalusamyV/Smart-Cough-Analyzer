# Smart-Cough-Analyzer
  •  Implemented signal processing logic to support non invasive health screening without hardware  dependency
# 🩺 Smart Cough Analyzer for Disease Prediction Using MATLAB

A MATLAB-based audio classification system designed to differentiate between **wet** and **dry** coughs using **MFCC** and **ZCR** features, enabling **non-invasive health screening** without hardware dependency.

---

## 📌 Overview
The **Smart Cough Analyzer** leverages digital signal processing and machine learning to analyze pre-recorded cough audio samples. By extracting key audio features like **Mel-Frequency Cepstral Coefficients (MFCC)** and **Zero-Crossing Rate (ZCR)**, the system classifies cough types, aiding in preliminary health assessments without physical medical devices.

---

## 🛠️ Features
- **Cough Type Classification** – Distinguishes between wet and dry coughs.
- **Feature Extraction** – Uses MFCC and ZCR for robust audio signal analysis.
- **MATLAB Implementation** – Fully developed in MATLAB for ease of use and integration.
- **Non-Invasive Screening** – Requires only audio input, no additional sensors or hardware.
- **Dataset-Based Analysis** – Works with pre-recorded audio datasets for testing and evaluation.

---

## 📦 Tech Stack
- **Programming Environment:** MATLAB
- **Signal Processing Techniques:** MFCC, ZCR
- **Dataset:** Pre-recorded cough audio samples
- **Classification Method:** MATLAB-based classification algorithms

---

## ⚙️ How It Works
1. **Load Dataset** – Import pre-recorded cough audio samples.
2. **Pre-Processing** – Normalize audio and apply noise reduction (if needed).
3. **Feature Extraction** – Compute MFCC and ZCR values for each audio file.
4. **Classification** – Apply classification logic to label the cough as wet or dry.
5. **Result Output** – Display classification results and feature statistics.

---

## 🚀 Usage
1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/Smart-Cough-Analyzer.git
   cd Smart-Cough-Analyzer
