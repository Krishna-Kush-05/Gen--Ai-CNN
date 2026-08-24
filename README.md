# Traffic Density Classification Using Transfer Learning

## Google Colab Lab Assignment – Pretrained Model

This project implements and compares three pretrained CNN models for **traffic-density image classification**:

- EfficientNetB0
- MobileNetV2
- ResNet50

The implementation is based on the research paper:

> **Comparison of CNN Models Using EfficientNetB0, MobileNetV2, and ResNet50 for Traffic Density with Transfer Learning**  
> Dhika Restu Fauzi and Gezant Ashabil Haqdu D. (2025)

The project uses the **Traffic Density Singapore** dataset and follows the main methodology described in the paper, including preprocessing, augmentation/oversampling, transfer learning, fine-tuning, evaluation, feature-map visualization, and comparison with the paper's reported results.

---

## 1. Group Members

| No. | Name | ID |
|---|---|---|
| 1 | Krishna Kushwah | 202401110039 |
| 2 | Vishal Shende | 202401110034 |
| 3 | Manmath Kornule | 202401110045 |

---

## 2. Objective

The objectives of this practical are:

1. Study a research paper that uses pretrained CNN models.
2. Understand the dataset and methodology used in the paper.
3. Implement the three pretrained models used in the paper.
4. Apply image preprocessing and data augmentation.
5. Fine-tune the pretrained models for traffic-density classification.
6. Evaluate the models using accuracy, precision, recall, F1-score and confusion matrices.
7. Visualize training/validation accuracy and loss.
8. Compare our implementation results with the results reported in the research paper.
9. Identify which pretrained model performs best for the traffic-density classification task.

---

## 3. Research Problem

Traffic congestion is an important problem in urban areas. Different traffic conditions can be identified from road images based on the number and arrangement of vehicles.

This project classifies a road image into one of five traffic-density classes:

1. **Empty**
2. **Low**
3. **Medium**
4. **High**
5. **Traffic Jam**

The purpose is to investigate how different pretrained CNN architectures perform on this image-classification problem.

---

## 4. Research Paper

### Paper Title

**Comparison of CNN Models Using EfficientNetB0, MobileNetV2, and ResNet50 for Traffic Density with Transfer Learning**

### Authors

Dhika Restu Fauzi and Gezant Ashabil Haqdu D.

### Year

2025

### Main Models Used

The paper compares:

- EfficientNetB0
- MobileNetV2
- ResNet50

All three models use pretrained ImageNet weights followed by a custom classification head and fine-tuning.

### Main Reported Finding

The paper reports that **ResNet50 achieved the highest validation accuracy among the three models**, at approximately **85%**, followed by EfficientNetB0 at approximately 81% and MobileNetV2 at approximately 79%.

---

## 5. Dataset

### Dataset Name

**Traffic Density Singapore**

### Kaggle Dataset

https://www.kaggle.com/datasets/rahat52/traffic-density-singapore

The notebook downloads the dataset using `kagglehub`.

### Classes

The project uses five classes:

```text
Empty
Low
Medium
High
Traffic Jam
