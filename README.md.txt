# Iris Recognition System using CNN (CASIA Dataset)

## Project Overview

This project implements an iris recognition system using deep learning techniques. It uses the CASIA Iris Dataset and applies image preprocessing, iris segmentation, and a Convolutional Neural Network (CNN) to classify individuals based on iris patterns.

The system demonstrates how biometric identification can be achieved using computer vision and deep learning.

---

## Tech Stack

- Python
- OpenCV
- NumPy
- TensorFlow / Keras
- Matplotlib

---

## Dataset

- CASIA Iris Dataset
- Contains iris images of ~108 subjects
- Each subject represents a unique class
- Total images: ~680+

---

## Project Workflow

1. Load iris dataset  
2. Preprocess images (grayscale conversion, normalization)  
3. Detect iris region using Hough Circle Transform (OpenCV)  
4. Train CNN model on labeled iris images  
5. Evaluate model using accuracy and loss curves  
6. Predict identity from unseen iris images  

---

## Model Details

- Model Type: Convolutional Neural Network (CNN)  
- Activation: ReLU (hidden layers), Softmax (output layer)  
- Loss Function: Categorical Crossentropy  
- Optimizer: Adam  

---

## Results

- Trained on ~680+ iris images across multiple classes  
- Achieved good classification accuracy on test data  
- Model successfully predicts subject identity from unseen iris images  
- Performance depends on image quality and proper iris segmentation  

---

## Limitations

- Sensitive to lighting and image quality  
- Requires centered eye images for accurate segmentation  
- Not deployed in real-time hardware systems  

---

## Screenshots

### Dataset Sample
![Dataset](assets/dataset.png)

### Training Performance
![Training](assets/training.png)

### Prediction Output
![Output](assets/output.png)

---

## Project Structure

- src/ → Main source code  
- tests/ → Test images and scripts  
- model/ → Trained model files  
- outputs/ → Prediction results  
- assets/ → Screenshots for README  

---

## Author

**Pravallika Maddala**