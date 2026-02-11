# Architectural Element Classification using CNNs

This project implements a complete computer vision pipeline to classify architectural images into 10 distinct categories. It utilizes **PyTorch** to build, train, and evaluate two different deep learning architectures: a custom-designed CNN and a standard ResNet-18.

## 📊 Dataset Overview
The project uses a dataset of approximately 11,000 images categorized into 10 architectural classes:
* Altar, Apse, Bell Tower, Column, Dome (inner), Dome (outer), Flying Buttress, Gargoyle, Stained Glass, and Vault.

**Data Management Highlights:**
* **Stratified Split:** 70% Training, 20% Validation, and 10% Test to maintain class balance.
* **Preprocessing:** Images resized to 64x64 pixels and normalized.
* **Augmentation:** Random horizontal flips and rotations (10°) applied to the training set to improve generalization.

## 🤖 Model Architectures

### 1. Custom CNN (MySmallCNN)
A lightweight but powerful architecture designed for efficiency:
* **4 Convolutional Blocks:** Utilizing LeakyReLU activations and Batch Normalization.
* **Residual Block:** Includes a skip connection in the final block to prevent gradient degradation.
* **Regularization:** Dropout layers (p=0.25 and p=0.5) to minimize overfitting.
* **Global Average Pooling:** Used before the final linear classifier to reduce parameter count.

### 2. ResNet-18
* Implemented using `torchvision.models`.
* Trained **from scratch** on the architectural dataset to provide a rigorous benchmark for the custom model.

## 📈 Performance Results
The models were evaluated on Accuracy, F1-score, and Balanced Accuracy.

| Model | Val Accuracy | Test Accuracy |
| :--- | :---: | :---: |
| **Custom CNN** | ~79.1% | TBD |
| **ResNet-18** | **~83.2%** | **~79.6%** |

*Note: ResNet-18 demonstrated superior performance, benefiting from its deeper residual structure.*

## 🚀 How to Use
1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/YOUR_USERNAME/Arch-Vision-CNN.git](https://github.com/YOUR_USERNAME/Arch-Vision-CNN.git)
    ```
2.  **Install Dependencies:**
    ```bash
    pip install torch torchvision matplotlib seaborn scikit-learn tqdm
    ```
3.  **Run the Notebook:**
    Open `Computer_Vision_with_CNN.ipynb` in Jupyter or Google Colab and run all cells.

## 🛠️ Technologies Used
* **Framework:** PyTorch
* **Data Handling:** NumPy, Pandas, Scikit-learn
* **Visualization:** Matplotlib, Seaborn
* **Progress Tracking:** tqdm
