
# Network Traffic Analysis using Machine Learning

## Overview

This project implements an advanced anomaly detection system for computer networks using machine learning techniques. By leveraging Intel's optimized AI tools and a combination of machine learning models, we achieve efficient and accurate detection of network anomalies in real-time.

## Key Features

- Real-time network traffic analysis
- Hybrid model approach combining Isolation Forest and Autoencoders
- Intel-optimized performance using oneAPI toolkit
- Comprehensive network packet analysis using Wireshark
- Automated anomaly detection and classification

## Technology Stack

### Intel AI Tools Integration

#### Intel Extension for TensorFlow
- Seamless integration with TensorFlow 2.10+
- Hardware-accelerated training and inference on Intel GPUs
- oneDNN optimization features
- Easy activation via environment variable:
  ```bash
  TF_ENABLE_ONEDNN_OPTS=1
  ```

#### Intel Distribution for Python
- Multi-core CPU optimization
- Native Intel tool integration
- Full compatibility with standard Python packages
- Enhanced performance for scientific computing

#### Intel Extension for scikit-learn
- Up to 100x acceleration for ML algorithms
- Multi-device support (CPU, GPU, FPGA)
- Simple integration:
  ```python
  from sklearnex import patch_sklearn
  patch_sklearn()
  ```

### Data Collection

#### Wireshark Capabilities
![Wireshark Interface](https://imgs.search.brave.com/eZPcDy6jX155eTNG-TC_-d6jzFp5rparfpL5l_zuycM/rs:fit:560:320:1/g:ce/aHR0cHM6Ly91cGxv/YWQud2lraW1lZGlh/Lm9yZy93aWtpcGVk/aWEvY29tbW9ucy90/aHVtYi9jL2NmL1dp/cmVzaGFya18zLjZf/c2NyZWVuc2hvdC5w/bmcvNTEycHgtV2ly/ZXNoYXJrXzMuNl9z/Y3JlZW5zaG90LnBu/Zw)

- Packet Information Collection
- Protocol Analysis and Decoding
- Statistical Analysis
- Advanced Filtering
- Traffic Visualization
- Expert Analysis System
- Protocol Hierarchy
- Flexible Export Options

### Dataset Features

```
Column       Non-Null Count   Dtype  
------       --------------   -----  
No.          117084 non-null  int64  
Time         117084 non-null  float64
Source       117084 non-null  object 
Destination  117084 non-null  object 
Protocol     117084 non-null  object 
Length       117084 non-null  int64  
Info         117084 non-null  object 
```

## Model Architecture

### Autoencoder Network

#### Input Layer
- Dynamic input dimension
- Raw input processing

#### Encoder
- Dense Layer 1: 64 neurons (ReLU)
- 20% Dropout
- Dense Layer 2: 32 neurons (ReLU)
- Bottleneck: 10 neurons (ReLU)

#### Decoder
- Dense Layer 1: 32 neurons (ReLU)
- 20% Dropout
- Dense Layer 2: 64 neurons (ReLU)
- Output Layer: Input dimension size (Sigmoid)

#### Training Configuration
- Optimizer: Adam
- Loss: Mean Squared Error
- Epochs: 20
- Batch Size: 32
- Anomaly Threshold: 99.9th percentile of MSE

### Ensemble Method

#### Isolation Forest
- Contamination: 0.0045
- Random State: 42
- Binary classification (-1: anomaly, 1: normal)

#### Random Forest Classifier
- Estimators: 100
- Random State: 42
- Refined anomaly detection (0: anomaly)

## Performance Analysis

### Training Time Comparison
#### Without Intel Extension
![Standard Training](https://github.com/nb0309/Network-Traffic-Analysis-using-Machine-learning/assets/93106796/f985f3b9-d78f-472d-8ef4-99b9871a1f66)

#### With Intel Extension
![Optimized Training](https://github.com/nb0309/Network-Traffic-Analysis-using-Machine-learning/assets/93106796/f6c8fe7f-30cd-4412-bf53-8e341ba3a609)

### Sample Anomaly Detection Results
```
No.         Time                                   Source                                    Destination  Protocol  Length   Info         anomaly
11901    379.582211  2409:40f4:100b:c1b6:b9fb:3ec3:5675:a236   2404:6800:4007:816::2002                5    1294   Port unreachable    1
19689    424.147757             2405:200:1630:a03::312c:c5b3   2409:40f4:100b:c1b6:b9fb:3ec3:5675:a236   12    2662   Encrypted Data    1
...
115757  6767.014478                           192.168.239.25                              224.0.0.251     7     201   PTR Query          1
```

## References

- [Network Intrusion Detection Research](https://www.hindawi.com/journals/misy/2022/6576023/)
- [Intel Python Distribution](https://www.intel.com/content/www/us/en/developer/tools/oneapi/distribution-for-python.html)
- [Intel oneAPI Platform](https://www.oneapi.io/)
- [Wireshark Documentation](https://www.wiresharp.org/)
