# 2026CT05163 — CNN Assignment

A detailed deep learning assignment notebook demonstrating the implementation, training, and evaluation of a Convolutional Neural Network (CNN). This repository contains the complete implementation in `2026CT05163_cnn_assignment.ipynb`.

## Overview

This project explores image classification using a Convolutional Neural Network. The notebook follows an end-to-end machine learning workflow:

1. Import required libraries and configure the environment
2. Load and inspect the image dataset
3. Preprocess and prepare training and validation data
4. Construct a CNN architecture
5. Configure the loss function and optimizer
6. Train the model across multiple epochs
7. Evaluate performance using accuracy and loss metrics
8. Visualize training results and model predictions

CNNs are suitable for this task because convolutional layers learn spatial features such as edges, textures, and patterns while pooling layers reduce dimensionality and improve computational efficiency.

## Repository Structure

```text
DNN_Assignment/
├── 2026CT05163_cnn_assignment.ipynb  # CNN implementation and experiments
└── README.md                          # Project documentation
```

## Assignment Notebook

Open `2026CT05163_cnn_assignment.ipynb` to review the complete implementation. The notebook is organized into the following sections:

- Environment and dependency setup
- Dataset loading and exploration
- Data preprocessing and augmentation
- CNN model definition
- Model compilation
- Training and validation
- Performance visualization
- Test or prediction examples
- Final observations

## Requirements

The notebook is expected to run in Jupyter Notebook or JupyterLab on Python 3.9 or later. A typical environment includes:

- Python 3.9+
- Jupyter Notebook or JupyterLab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- TensorFlow or Keras
- scikit-learn

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/thevinay03/DNN_Assignment.git
cd DNN_Assignment
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate the environment:

**Linux/macOS:**

```bash
source .venv/bin/activate
```

**Windows:**

```bash
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install jupyter numpy pandas matplotlib seaborn tensorflow scikit-learn
```

For a GPU-enabled TensorFlow installation, use an environment that has compatible CUDA and cuDNN versions.

### 4. Launch Jupyter

```bash
jupyter notebook
```

Open `2026CT05163_cnn_assignment.ipynb` and run all cells in order.

## Dataset

The notebook loads and preprocesses image data for supervised classification. Before execution, verify that:

- The dataset is available locally or through the loading code in the notebook
- Image files can be read by the selected framework
- Class folders or labels match the dataset format
- The training and validation splits are defined consistently

The data pipeline may include resizing, normalization, label encoding, batching, shuffling, and optional augmentation. Normalizing pixel values generally improves numerical stability and makes training more efficient.

## CNN Architecture

A typical CNN used for image classification consists of:

- **Convolutional layers:** extract local spatial features
- **Activation functions:** add non-linear representations
- **Pooling layers:** reduce spatial dimensions and retain important features
- **Dropout:** reduce overfitting by randomly disabling neurons during training
- **Flatten or Global Pooling:** convert feature maps into a compact vector
- **Dense layers:** combine learned features for classification
- **Output layer:** generates a probability or class prediction

The exact layer sizes, activations, and hyperparameters are defined in the notebook.

## Training Configuration

Training behavior is controlled by parameters such as:

- Number of epochs
- Batch size
- Learning rate
- Optimizer
- Loss function
- Validation split
- Random seed
- Model callbacks

### Common configuration

| Component | Purpose |
|---|---|
| Adam optimizer | Adaptive gradient-based weight updates |
| Cross-entropy loss | Measures classification prediction error |
| Accuracy | Tracks the proportion of correct predictions |
| Validation set | Estimates generalization performance |

## Evaluation

Model performance can be evaluated using:

- Training and validation accuracy
- Training and validation loss
- Confusion matrix
- Precision, recall, and F1-score
- Classification report
- Sample prediction visualization

These metrics help distinguish between underfitting, suitable fitting, and overfitting.

## Results and Visualization

The notebook should be used to inspect:

- Loss curves across epochs
- Accuracy curves across epochs
- The final training and validation scores
- Misclassified samples
- Confusion patterns between classes

For reproducible reporting, record the same metrics and hyperparameters each time the model is retrained.

## How to Reproduce the Experiment

1. Open the notebook in Jupyter.
2. Restart the kernel and clear previous outputs if needed.
3. Run each cell from top to bottom.
4. Verify dataset loading and preprocessing.
5. Train the CNN.
6. Review metrics and plots.
7. Update or tune hyperparameters only after establishing a baseline.

## Improving the Model

Possible experiments include:

- Increasing or decreasing the number of convolutional filters
- Adding batch normalization
- Tuning the learning rate
- Adding or changing dropout rates
- Applying stronger data augmentation
- Using early stopping and learning-rate scheduling
- Trying transfer learning with a pre-trained model
- Performing k-fold cross-validation
- Testing additional regularization techniques

## Troubleshooting

### Module not found

Install the missing package inside the active environment:

```bash
python -m pip install <package-name>
```

### Dataset or file path not found

Check the working directory and update the notebook path to the correct dataset location.

### Memory or resource errors

Reduce the batch size, input image dimensions, or model size. Close unused applications or use a machine with more memory.

### Slow training

Use a GPU-enabled TensorFlow environment if available, reduce image resolution, or increase the batch size within memory limits.

## Academic Use

This repository is intended as a CNN assignment submission and learning resource. Replace or refine any notebook-specific results, dataset details, and conclusions before final submission.

## Author

**Student:** 2026CT05163

**Repository:** [thevinay03/DNN_Assignment](https://github.com/thevinay03/DNN_Assignment)
