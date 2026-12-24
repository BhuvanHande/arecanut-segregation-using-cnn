
# Arecanut Segregation Using CNN

A deep learning project that uses a Convolutional Neural Network (CNN) to classify arecanuts into five varieties based on image data.

## Overview

This project explores image-based arecanut classification using TensorFlow and Keras. A CNN model was developed to learn visual features from labeled images and classify arecanuts into five categories.

## Classification Categories

- Jini
- Lindi
- Mora
- Mothi
- Sevardhana

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib

## Model Architecture

The CNN model consists of:

- Input layer for 32 × 32 RGB images
- Convolutional layers with 16 and 32 filters
- Max pooling layer
- Flatten layer
- Dense output layer for classification

## Implementation

1. Loaded and organized labeled image datasets.
2. Resized input images to 32 × 32 pixels.
3. Applied image preprocessing and brightness augmentation.
4. Built and trained a CNN model using TensorFlow and Keras.
5. Implemented image prediction using the trained model.

## Project Structure

```text
arecanut-segregation-using-cnn/
├── train.py
├── predict.py
├── requirements.txt
├── README.md
└── sample_images/
```

## Installation

Clone the repository:

```bash
git clone https://github.com/BhuvanHande/arecanut-segregation-using-cnn.git
cd arecanut-segregation-using-cnn
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Author
- **Bhuvan Hande** — [GitHub](https://github.com/BhuvanHande)
- **Ashwin Poojary**
