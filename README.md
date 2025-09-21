# ECG Signal Denoising and R-Peak Detection

This repository presents an end-to-end pipeline for **electrocardiogram (ECG) signal denoising and R-peak detection**, developed and trained using the [MIT-BIH Arrhythmia Database](https://physionet.org/content/mitdb/).  
The project leverages recurrent neural networks (RNNs), specifically **LSTM** and **GRU** architectures, to enhance ECG interpretation in noisy conditions.  

---

## Abstract  
Electrocardiogram (ECG) analysis plays a critical role in clinical diagnostics. However, raw ECG signals are often corrupted by noise, making accurate detection of R-peaks challenging.  
This work introduces a **two-stage deep learning framework**:  

1. A **denoising LSTM model** trained to filter out noise from ECG waveforms.  
2. A **GRU-based R-peak detector** that learns to localize R-peaks in denoised signals.  

The models are subsequently **chained into a unified pipeline**, demonstrating improved robustness compared to direct R-peak detection.  

---

## Methodology  

### 1. Dataset Preparation  
- Source: **MIT-BIH Arrhythmia Database** (PhysioNet).  
- Each ECG record was truncated to the **first 10,000 points** to reduce computational load during training.  
- Labels corresponding to R-peak locations were extracted for supervised training of the GRU model.  

### 2. Data Augmentation  
To improve generalization, augmentation strategies were applied:  
- **Scaling** of amplitudes  
- **Gaussian noise injection**  
- **Segment slicing with stride**  

### 3. Model Architectures  
- **Denoiser:** An **LSTM-based sequence model** that reconstructs clean ECG signals from noisy inputs.  
- **R-Peak Detector:** A **GRU-based classifier** trained to detect the presence of R-peaks at each time step.  
- **Chained Model:** Sequential integration of the denoiser and detector to form an **end-to-end ECG analysis pipeline**.  

### 4. Training & Evaluation  
- Models trained using truncated ECG sequences with mini-batch optimization.  
- Loss functions:  
  - MSE for denoising task.  
  - Binary cross-entropy with Logits for R-peak detection.  
- Performance measured on a held-out subset of MIT-BIH data.  
