# Problem Set 01 – CNN Model for Chest X-ray Image Classification

## Objective
The goal of this project is to build a Convolutional Neural Network (CNN) model that can classify chest X-ray images into two categories:

• Normal
• Pneumonia

The model automatically detects whether a patient has pneumonia from an X-ray image.

---

## Dataset Description
The dataset contains 5,863 chest X-ray images collected from pediatric patients aged 1 to 5 years.

Dataset structure:

train folder
- NORMAL
- PNEUMONIA

val folder
- NORMAL
- PNEUMONIA

test folder
- NORMAL
- PNEUMONIA

All images are JPEG format.

Train dataset is used to train the model.
Validation dataset is used to check performance during training.
Test dataset is used to evaluate final accuracy.

---

## Methodology

### Step 1 – Data Preprocessing
Images are loaded using ImageDataGenerator.

Preprocessing includes:
• Resize images to 150 × 150 pixels
• Normalize pixel values (scale between 0 and 1)
• Automatically assign labels from folder names

---

### Step 2 – CNN Model Architecture
Convolutional Neural Network (CNN) is used for image classification.

Model layers:

1. Convolution layer – extracts features from image
2. MaxPooling layer – reduces image size
3. Convolution layer
4. MaxPooling layer
5. Convolution layer
6. Flatten layer – converts 2D data into 1D
7. Dense layer – learns patterns
8. Output layer – predicts Normal or Pneumonia

Activation functions:
ReLU – hidden layers
Sigmoid – output layer

---

### Step 3 – Model Training
Training settings:

Optimizer: Adam
Loss Function: Binary Crossentropy
Metric: Accuracy
Epochs: 10

The model learns patterns from training images.

---

### Step 4 – Model Evaluation
Model is tested using test dataset.

Final Accuracy:

0.7099 (≈ 71%)

This means the model correctly predicts about 71 out of 100 images.

---

## Result
The CNN model successfully identifies pneumonia from chest X-ray images.

Although accuracy is moderate, the model demonstrates the ability of deep learning in medical image classification.

---

## Conclusion
CNN models are effective for image classification tasks, especially in healthcare.

Improvements can be made by:
• increasing epochs
• using larger dataset
• applying transfer learning models (ResNet, VGG16)
• improving preprocessing techniques