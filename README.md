🧠 Brain Tumor Classification using Deep Learning and Machine Learning

A research-oriented deep learning project that classifies brain tumors from MRI images by combining advanced CNN architectures with traditional machine learning classifiers. This project focuses on feature extraction, dimensionality reduction, and robust evaluation techniques to achieve reliable and explainable results.

📌 Project Overview

This project builds an end-to-end pipeline that:

Trains state-of-the-art Convolutional Neural Networks (CNNs)

Extracts deep features from MRI brain images

Applies Principal Component Analysis (PCA) for feature reduction

Trains Machine Learning classifiers

Evaluates performance using cross-validation and visual tools

The pipeline is designed to replicate a base research paper’s methodology for brain tumor detection.

🧠 Models Used
Deep Learning Models

DenseNet201

InceptionResNetV2

EfficientNetB5

Machine Learning Classifiers

Support Vector Machine (SVM)

Multi-Layer Perceptron (MLP)

Gaussian Naive Bayes (GNB)

🧩 Methodology

Image loading and preprocessing

CNN model fine-tuning

Deep feature extraction

Standardization using StandardScaler

Dimensionality reduction using PCA (99% variance retained)

5-Fold cross-validation

Final evaluation using:

Confusion matrices

Classification reports

t-SNE visualizations

📂 Dataset Structure

The project expects this folder layout:

brain_tumor_mris/
├── Training/
│   ├── glioma/
│   ├── meningioma/
│   ├── pituitary/
│   └── no_tumor/
└── Testing/
    ├── glioma/
    ├── meningioma/
    ├── pituitary/
    └── no_tumor/

⚙️ Installation

Clone the repository and install dependencies:

git clone https://github.com/your-username/brain-tumor-classification.git
cd brain-tumor-classification
pip install -r requirements.txt


Or install manually:

pip install torch torchvision timm efficientnet_pytorch scikit-learn matplotlib tqdm pillow numpy

▶️ How to Run

Run the project with:

python main.py


The script will automatically:

Train models

Extract features

Perform PCA

Train ML classifiers

Generate evaluation plots

📁 Output

All outputs are saved inside:

finaloutputptds2/


Includes:

Trained model weights (.pth)

Confusion matrix plots

t-SNE visualizations

📈 Results

The model performance is evaluated using:

Accuracy

Precision

Recall

F1-score

Confusion matrices

Cross-validation results

👩‍💻 Author

Deepika R

