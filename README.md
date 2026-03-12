# EEG Signal Processing and Analysis using Python

## 📌 Project Overview

This project focuses on understanding basic signal processing techniques using Python.
Different operations such as signal generation, filtering, windowing, downsampling, and time-frequency analysis are performed to study signal behaviour.

A real EEG (Electroencephalogram) signal sampled at **256 Hz** is also analyzed to understand its characteristics in time domain, frequency domain, and time-frequency domain.

---

## 🎯 Objectives

* Understand fundamental signal processing concepts using Python
* Analyze EEG signal characteristics in different domains
* Apply Short-Time Fourier Transform (STFT) for time-frequency analysis
* Observe the effect of filtering, sampling, and windowing on signal representation

---

## ⚙️ Technologies and Libraries Used

* Python
* NumPy
* SciPy
* Matplotlib
* Jupyter Notebook

---

## 📊 Signal Processing Techniques Implemented

* Chirp signal generation
* Window functions (Hamming, Hanning, etc.)
* Low-pass filtering
* Downsampling
* Zero-padding
* Discrete Fourier Transform (DFT)
* Short-Time Fourier Transform (STFT)
* Spectrogram visualization

---

## 🧠 EEG Signal Analysis

* Loaded EEG data from MATLAB (.mat) file
* Analyzed signal behaviour in time domain
* Observed frequency components using Fourier analysis
* Performed time-frequency analysis using STFT
* Studied how processing parameters affect signal resolution

---

## 📈 Results and Observations

* Filtering helped reduce noise and improve signal clarity
* Downsampling reduced data size while preserving important trends
* STFT provided better understanding of signal variation over time
* Window size and overlap affected time and frequency resolution

---

## 🚀 How to Run the Project

1. Clone this repository
2. Install required libraries:

```
pip install numpy scipy matplotlib
```

3. Open the Jupyter Notebook:

```
jupyter notebook Analysis_of_EEG_Data.ipynb
```

4. Run all cells to view signal analysis and visualizations

---

## 📚 Learning Outcomes

* Practical understanding of signal processing workflow
* Experience in analyzing biomedical signal data
* Improved Python programming and visualization skills
* Better understanding of time-frequency signal analysis

---

## 📌 Future Improvements

* Apply machine learning techniques for EEG signal classification
* Explore advanced filtering methods
* Perform real-time signal analysis
