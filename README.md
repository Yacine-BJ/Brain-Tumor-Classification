# Brain Tumor Classification

<img src="docs/assets/banner.svg" alt="Brain Tumor Classification: four MRI classes with DenseNet121 transfer learning" width="100%">

A deep learning model that sorts brain MRI images into four classes: glioma, meningioma, pituitary tumor and no tumor. It is also tested on a second dataset, where it does clearly less well.

> This is a study project, not a medical device.

## Results

| Test data | Images | Accuracy |
|---|---|---|
| Validation split of the main dataset | 1,311 | 97.3% (best epoch) |
| External dataset (SARTAJ) | 394 | 77.9% |

The main dataset's test split was also used to monitor training, so 97.3% is a validation score.

On the external dataset, the model misses most gliomas:

| Class | Precision | Recall | F1 | Images |
|---|---|---|---|---|
| Glioma | 0.94 | 0.30 | 0.45 | 100 |
| Meningioma | 0.71 | 1.00 | 0.83 | 115 |
| No tumor | 0.77 | 0.98 | 0.87 | 105 |
| Pituitary | 0.87 | 0.80 | 0.83 | 74 |

Of the 100 gliomas, 39 were read as meningioma and 22 as no tumor. High accuracy on one dataset did not carry over to another.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture-dark.svg">
  <img src="docs/assets/architecture-light.svg" alt="An MRI image is prepared, passed through DenseNet121 and a classifier, and given one of four classes" width="100%">
</picture>

- **Preparation:** images are resized to 128 × 128 and standardised one by one. Training images are randomly flipped, rotated and zoomed.
- **Model:** DenseNet121 with ImageNet weights. The first 150 layers are frozen and the rest are fine-tuned.
- **Classifier:** global average pooling, a 256-unit layer, batch normalisation and dropout of 0.5.
- **Training:** Adam with a learning rate of 0.0001, for up to 10 epochs with early stopping.
- **Demo:** a Gradio app takes an image and returns the predicted class with its confidence.

## Data

- Training and validation: [Brain Tumor MRI Dataset](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset), with 5,712 training images
- External test: [SARTAJ](https://www.kaggle.com/datasets/sartajbhuvaji/brain-tumor-classification-mri), test folder

## Run it

The [notebook](Brain_Tumor_Classification_yacine_ben_jdidia.ipynb) was written for Google Colab. It downloads both datasets from Kaggle and saves the model to your Google Drive. A GPU is recommended.

## Built with

Python, TensorFlow and Keras, scikit-learn, Matplotlib and Gradio.
