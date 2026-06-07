# GuardNet - Shoplifting Detection with LLM Summarization

GuardNet is an end-to-end intelligent retail surveillance system that combines deep learning, computer vision, human pose analysis, and large language models to detect shoplifting incidents and generate human-readable incident summaries.

The system first identifies suspicious behavior using a motion-aware video classification model. If shoplifting activity is detected, a second-stage analysis pipeline performs object detection, human pose estimation, event extraction, and automated incident summarization.

---

## Overview

Traditional surveillance systems can detect motion but often fail to explain suspicious events in a way that security personnel can quickly understand.

GuardNet addresses this challenge through a multi-stage architecture:

1. Motion-guided shoplifting classification
2. Object and person detection
3. Human pose analysis
4. Event timeline extraction
5. Natural-language incident summarization

The result is an explainable surveillance pipeline that not only identifies suspicious behavior but also provides clear descriptions of what occurred.

---

## System Architecture

Video Input
→ Motion-Guided Frame Sampling
→ MobileNetV2 Feature Extraction
→ BiLSTM Temporal Modeling
→ Multiple Instance Learning
→ Shoplifting Classification
→ YOLOv8 Object Detection
→ YOLOv8 Pose Estimation
→ Event Timeline Generation
→ Mistral LLM Summarization
→ Human-Readable Incident Report

---

## Key Features

### Motion-Aware Video Classification

* Motion energy computation
* Peak-based clip extraction
* Multiple Instance Learning (MIL)
* MobileNetV2 feature extraction
* Bidirectional LSTM temporal modeling

### Object Detection

* YOLOv8-based retail item detection
* Person detection
* Concealment container identification

### Human Pose Analysis

* YOLOv8 Pose estimation
* Wrist tracking
* Hand-object interaction analysis
* Behavior understanding

### Event Detection

* Item pickup detection
* Concealment detection
* Entry timestamp detection
* Exit timestamp detection

### Automated Incident Reporting

* LLM-powered event summarization
* Structured timeline generation
* Human-readable explanations
* Fallback rule-based summaries

---

## Technologies Used

* Python
* TensorFlow / Keras
* MobileNetV2
* BiLSTM
* Multiple Instance Learning
* OpenCV
* YOLOv8
* YOLOv8 Pose
* Mistral LLM
* NumPy
* Pandas

---

## Dataset Sources

The system was trained and evaluated using a combination of:

* UCF Crime Dataset
* Shop Dataset
* MERL Shopping Dataset
* Public CCTV footage

These datasets provide both normal shopping behavior and shoplifting scenarios across diverse retail environments.

---

## Results

### Baseline Model

* Accuracy: 61.9%
* Precision: 58.8%
* Recall: 64.3%
* F1 Score: 61.0%

### Proposed Model

* Accuracy: 92.2%
* Precision: 88.7%
* Recall: 96.9%
* F1 Score: 92.7%
* ROC-AUC: 96.5%

The motion-guided MobileNetV2 + BiLSTM architecture significantly outperformed the baseline CNN-LSTM model while maintaining high recall for theft detection.

---

## Repository Structure

```text
GuardNet/
│
├── code_file.ipynb
├── Project_Report.pdf
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Notes

Large datasets, trained model checkpoints, and cached video clips are not included in this repository due to storage constraints.

---

## Future Improvements

* Early-intent prediction
* Real-time Kafka streaming
* GPU-optimized deployment
* Learned event reasoning models
* Expanded surveillance datasets

---

## Author

Chetana Muralidharan

Master's Student | Applied Data Intelligence
GitHub: https://github.com/ChetanaMuralidharan
