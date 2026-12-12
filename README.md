# Convolutional Neural Networks (CNN)

A collection of computer vision experiments based on
the National Immersion Program at NIT Goa, June 2025.

## Projects

- Cats vs Dogs Classification — Completed
- Flower Classification — Completed
- Balloon Detection / Segmentation — Upcoming

## 1. Cats vs Dogs Classification

Binary image classification using two approaches:

- Custom CNN
- MobileNetV2 Transfer Learning

| Model | Validation Accuracy | Test Accuracy | Test Loss |
|---|---:|---:|---:|
| Custom CNN | 50.00% | 51.22% | 0.693 |
| MobileNetV2 | 97.50% | 97.56% | 0.066 |

### Model Comparison

![Cats vs Dogs Comparison](results/cats_vs_dogs/model_comparison.png)

## 2. Flower Classification

Multiclass image classification across three classes:

- Daisy
- Dandelion
- Rose

Two models were implemented:

- Custom CNN with four convolutional blocks
- MobileNetV2 Transfer Learning

| Model | Validation Accuracy | Test Accuracy | Test Loss |
|---|---:|---:|---:|
| Custom CNN | 60.00% | 43.75% | 1.0899 |
| MobileNetV2 | 86.67% | 93.75% | 0.2577 |

### Model Comparison

![Flower Comparison](results/flowers/model_comparison.png)

## Datasets

[Download ML Datasets](https://drive.google.com/drive/folders/1sGDnZr535M2pswi_bl-izQ7utaGY5bQi?usp=drive_link)

Extract the datasets into the following structure:

```text
datasets/
├── cats_vs_dogs/
│   ├── cats/
│   └── dogs/
└── flowers/
    ├── daisy/
    ├── dandelion/
    └── rose/
```

## Technologies

- Python
- TensorFlow
- Keras
- MobileNetV2
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab
- Jupyter Notebook

## Installation

```bash
pip install -r requirements.txt
```

Open the corresponding notebook and run the cells
in order after configuring the dataset location.

## Conclusion

Transfer learning substantially improved classification
performance on both small image datasets.

The reported results are experimental and are based on
small test sets, rather than production-scale benchmarks.

## 3. Balloon Instance Segmentation

This project implements balloon detection and instance segmentation using
Mask R-CNN with a pretrained ResNet-50 FPN backbone.

### Features

- Polygon annotation processing
- Custom PyTorch dataset
- Instance segmentation
- Bounding box detection
- Transfer learning
- Held-out test evaluation
- Visual prediction analysis

### Dataset

The experiment uses 74 annotated balloon images from the
Matterport Balloon Dataset.

[Original annotated dataset](https://github.com/matterport/Mask_RCNN/releases/download/v2.1/balloon_dataset.zip)

### Model Performance

| Metric | Test Result |
|---|---:|
| Bounding Box mAP | 57.02% |
| Bounding Box mAP50 | 71.00% |
| Segmentation mAP | 61.88% |
| Segmentation mAP50 | 69.71% |

### Training Curves

![Training Curves](results/balloons/training_curves.png)

### Model Predictions

![Balloon Predictions](results/balloons/balloon_predictions.png)

### Trained Model

The pretrained checkpoint is available in the
[GitHub Releases](../../releases) section.

Download `balloon_mask_rcnn.pth` and place it in
`models/balloons/`.

### Notebook

[Balloon Detection CNN](notebooks/03_Balloon_Detection_CNN.ipynb)

## Author
Saachi Ghadge