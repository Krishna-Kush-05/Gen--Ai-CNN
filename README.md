# Traffic Density Classification with Transfer Learning

A Google Colab group experiment comparing three ImageNet-pretrained CNNs for five-class road-image traffic density classification: EfficientNetB0, MobileNetV2 and ResNet50.

[Open notebook in Colab](https://colab.research.google.com/github/Krishna-Kush-05/Gen--Ai-CNN/blob/main/gen_ai_pr_1.ipynb) · [Notebook](gen_ai_pr_1.ipynb)

## Recorded results

The saved notebook evaluated all three fine-tuned models on the same balanced, held-out 320-image test set (64 images per class).

| Model | Test accuracy | Macro F1 (rounded) | Test loss | Parameters |
|---|---:|---:|---:|---:|
| EfficientNetB0 | 84.69% | 0.85 | 0.3518 | 4,055,976 |
| MobileNetV2 | 86.56% | 0.86 | 0.3326 | 2,264,389 |
| ResNet50 | **88.13%** | **0.88** | 0.3593 | 23,597,957 |

ResNet50 had the highest recorded accuracy, while MobileNetV2 achieved comparable accuracy with about one tenth as many parameters. These are saved notebook results from a single experiment, not a new run. They are not a latency, mobile deployment or real-world traffic-system benchmark. The source paper's reported validation scores and these test scores are not a like-for-like improvement comparison.

## Dataset and method

[Traffic Density Singapore dataset](https://www.kaggle.com/datasets/rahat52/traffic-density-singapore), containing Empty, Low, Medium, High and Traffic Jam classes.

| Split | Original images | After balancing |
|---|---:|---:|
| Training | 3,378 | 5,930 |
| Validation | 340 | 340 |
| Test | 320 | 320 |

Only the training split is augmented/oversampled (rotation, flips, shifts and zoom). The validation and test splits retain the supplied distribution. All models consume 224×224 RGB images, use architecture-appropriate preprocessing and a five-class classification head. Each is trained first with a frozen pretrained backbone, then fine-tuned with a smaller learning rate. The notebook saves training histories, confusion matrices, classification reports and intermediate feature-map visualizations.

## Reproduce

1. Open the notebook in Colab and select a GPU runtime (T4 was used in the recorded experiment).
2. Obtain access to the Kaggle dataset and upload your own Kaggle API token when prompted. Keep tokens private; never commit token files or notebook output containing a secret. Clear sensitive outputs before sharing a notebook.
3. Run the cells in order to download the dataset, prepare the separate splits, train and evaluate the three models.
4. Compare the printed test metrics and review the charts. Training time and numbers can change across environments or seeds.

**Stack:** Python, TensorFlow/Keras, scikit-learn, NumPy, pandas, Matplotlib, Seaborn, Google Colab.

## Reference and credits

Based on Fauzi, D. R. & Haqdu D., G. A. (2025), *Comparison of CNN Models Using EfficientNetB0, MobileNetV2, and ResNet50 for Traffic Density with Transfer Learning*, Journal of Intelligent Systems Technology and Informatics, 1(1), 22–30. [Reference paper](https://www.researchgate.net/publication/395443135_Comparison_of_CNN_Models_Using_EfficientNetB0_MobileNetV2_and_ResNet50_for_Traffic_Density_with_Transfer_Learning).

Group project: Krishna Kushwah, Vishal Shende and Manmath Kornule.
