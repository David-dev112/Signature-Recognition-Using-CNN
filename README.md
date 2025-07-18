# Signature-Recognition-Using-CNN


This project focuses on signature recognition by developing a program to identify individuals based on their signature images. Utilizing Convolutional Neural Networks (CNNs), the project processes and segments signatures, performs a train-test split, and evaluates the effectiveness of CNN-based feature extraction compared to traditional methods like HOG (Histogram of Oriented Gradients) and SIFT (Scale-Invariant Feature Transform).

# Objectives
Process and segment signature images for each individual.

Perform a train-test split on the dataset.

Implement a CNN model for signature recognition.

Compare CNN-based feature extraction with traditional methods (HOG, SIFT).

Analyze model performance using metrics such as precision, recall, F-measure, and overall accuracy.

Provide visualizations of train and test errors or accuracies.


# Tools and Technologies

Programming Language: Python


# Libraries:

OpenCV: For image processing and feature extraction (HOG, SIFT).

TensorFlow/Keras: For implementing the CNN model.

NumPy: For numerical operations and data manipulation.

pandas: For data handling and manipulation.

Matplotlib/Seaborn: For visualizations and plotting train-test errors or accuracies.


# Getting Started

### Clone the Repository:

git clone https://github.com/yourusername/signature-recognition-cnn.git

cd signature-recognition-cnn


### Install Required Libraries: Ensure you have all necessary libraries installed:

pip install -r requirements.txt


# Dataset Preparation:

Place your signature images in the appropriate directory structure.

The program will process and segment these images into separate folders for each individual.

Running the Program: Execute the main script to process images, train the CNN model, and evaluate its performance:


# Evaluation Metrics


## Precision: 
Measures the accuracy of positive predictions.

## Recall: 
Measures the ability of the model to find all relevant cases.

## F-measure: 
The harmonic mean of precision and recall.

## Overall Accuracy: 
The ratio of correctly predicted instances to the total instances.


# Contributing
Contributions are welcome! If you have suggestions for improvements or additional features, feel free to submit issues or pull requests.


Acknowledgments
OpenCV Documentation
TensorFlow Documentation
Keras Documentation
