# Deep Learning-Based Spectrum Sensing for Cognitive Radio Networks

## Overview

This project focuses on developing an intelligent spectrum sensing system for **Cognitive Radio Networks (CRNs)** using Deep Learning techniques.

Spectrum sensing enables cognitive radios to identify unused frequency bands (spectrum holes) and utilize available spectrum efficiently without interfering with licensed primary users.

Traditional spectrum sensing techniques often struggle in low Signal-to-Noise Ratio (SNR) environments. To address this challenge, this project explores a hybrid deep-learning architecture that combines CNN, Bidirectional LSTM (Bi-LSTM), and Squeeze-and-Excitation (SE) Attention with a curriculum learning strategy.

The proposed approach aims to improve signal classification and spectrum detection performance under varying channel conditions.

## Research Objectives

- Develop a deep-learning-based spectrum sensing framework for cognitive radio networks.
- Improve signal detection under low-SNR conditions.
- Extract meaningful spatial and temporal features from received I/Q signals.
- Integrate attention mechanisms to enhance feature representation.
- Apply curriculum learning to improve model training across different noise conditions.
- Evaluate the model using classification and detection performance metrics.

## Dataset

**RadioML 2016.10a**

The project utilizes the RadioML 2016.10a dataset, a widely used dataset for radio signal classification research.

Dataset characteristics:
- Contains modulated radio signals represented as I/Q samples.
- Includes different modulation types.
- Covers SNR levels ranging from **-20 dB to +18 dB**.
- Supports evaluation under varying noise conditions.

## Proposed Architecture

The proposed model integrates three deep-learning components:

### 1. Convolutional Neural Network (CNN)
- Extracts important features from raw I/Q signal representations.
- Learns local patterns in received signals.
- Provides meaningful feature representations for subsequent layers.

### 2. Bidirectional LSTM (Bi-LSTM)
- Captures sequential dependencies in signal data.
- Processes temporal information in both forward and backward directions.
- Helps identify patterns across signal sequences.

### 3. Squeeze-and-Excitation (SE) Attention
- Learns channel-wise feature importance.
- Recalibrates feature representations.
- Helps the network focus on more informative signal features.

### Overall Architecture

CNN → Bi-LSTM → SE Attention → Classification

## Curriculum Learning Strategy

A key aspect of this research is the implementation of a **four-stage cumulative SNR curriculum learning strategy**.

Instead of exposing the model to all noise conditions simultaneously, the training approach progressively introduces different SNR conditions.

The objective is to help the model learn signal characteristics under comparatively easier conditions before handling more challenging noisy environments.

## Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Deep Learning Framework | TensorFlow |
| Model Architecture | CNN, Bi-LSTM |
| Attention Mechanism | Squeeze-and-Excitation |
| Learning Strategy | Curriculum Learning |
| Dataset | RadioML 2016.10a |
| Application Domain | Cognitive Radio Networks |

## Experimental Results

The reported experimental results include:

| Evaluation Metric | Result |
|---|---:|
| Classification Accuracy | 73.64% |
| ROC-AUC | 0.988 |

These results demonstrate the model's classification performance and its ability to distinguish signal classes across the evaluated conditions.

*Note: Results are project-reported experimental values. Refer to the final experimental configuration for exact evaluation splits and metric calculation details.*

## Applications

- Cognitive Radio Networks
- Dynamic Spectrum Access
- Wireless Communication Systems
- Spectrum Utilization Optimization
- Intelligent Radio Signal Detection
- Next-Generation Wireless Networks

## Research Significance

This research explores how hybrid deep-learning architectures and curriculum learning can contribute to more effective spectrum sensing.

Combining CNN-based feature extraction, Bi-LSTM temporal learning, and SE attention provides a framework for studying signal detection in challenging wireless environments.

## Future Scope

- Explore transformer-based architectures for spectrum sensing.
- Improve detection performance under extremely low-SNR conditions.
- Investigate real-time spectrum sensing.
- Evaluate generalization across different wireless environments.
- Explore deployment in software-defined radio (SDR) platforms.

## Research Presentation

This research was presented at **IEEE QPAIN 2026, Bangladesh**.

## Author

**Parimala Dharshini M**

B.Tech – Information Technology  
SRM Institute of Science and Technology, Ramapuram

GitHub: [@Parimala-15](https://github.com/Parimala-15)

---

*Exploring intelligent spectrum sensing through deep learning for efficient and reliable wireless communication.*
