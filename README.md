
# Fruits-360 Image Recognition with CNN

A Convolutional Neural Network (CNN) built with TensorFlow and Keras to classify 100×100 fruit and vegetable images from the **Fruits-360** dataset. Developed in Google Colab with GPU acceleration.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Laft99/Machine-Learning/blob/main/imageRecongition.ipynb)

---

## Overview

This project implements an image classification pipeline using a sequential CNN architecture trained on the Fruits-360 dataset (`100x100` resolution). The notebook handles dataset extraction from Google Drive, path verification, sample visualization, and model definition/training using TensorFlow/Keras.

## Dataset

* **Name:** Fruits-360 (`100x100` version)
* **Structure:**
  * `fruits-360_dataset_100x100/fruits-360/Training`
  * `fruits-360_dataset_100x100/fruits-360/Test`
* **Image Dimensions:** `100 × 100` pixels (RGB)

## Tech Stack

* **Python 3**
* **TensorFlow / Keras** (`Sequential`, `Conv2D`, `MaxPooling2D`, `Flatten`, `Dense`, `Dropout`, `ImageDataGenerator`)
* **NumPy & Pillow (PIL)** for image handling and array operations
* **Matplotlib** for sample image visualization
* **Google Colab** (T4 GPU runtime & Google Drive integration)

## Getting Started


### Running the Notebook

1. Click the **Open In Colab** badge at the top of this README or open `imageRecongition.ipynb` directly in Google Colab.
2. Enable GPU acceleration via **Runtime → Change runtime type → T4 GPU**.
3. Run the cells sequentially:
   * **Mount Google Drive:** Grants access to `/content/drive`.
   * **Extract Dataset:** Unzips `100x100only.zip` into `/content/fruitsReady`.
   * **Verify & Preview:** Confirms directory structure and displays a sample image (`Apple 6/r0_0_100.jpg`).
   * **Data Preprocessing & Training:** Feeds images through `ImageDataGenerator` into the CNN model.

## Repository Structure

```text
├── imageRecongition.ipynb   # Main Google Colab notebook
└── README.md                # Project documentation
