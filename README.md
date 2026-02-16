# MNIST Classifier with TensorFlow/Keras

A complete implementation of a neural network classifier for the MNIST handwritten digit dataset using TensorFlow and Keras. This project demonstrates best practices in deep learning including dropout regularization, early stopping, and comprehensive model evaluation.

## 📋 Features

- **Data Preprocessing**
  - Automatic MNIST dataset loading
  - Pixel normalization (0-1 scaling)
  - Flattening of 28x28 images to 784-dimensional vectors
  - One-hot encoding for labels

- **Model Architecture**
  - 2 hidden dense layers with 512 neurons each
  - ReLU activation functions
  - Dropout layers (30% rate) for regularization
  - Softmax output layer for 10-class classification

- **Training Optimization**
  - Adam optimizer
  - Categorical cross-entropy loss
  - Early stopping with patience of 3 epochs
  - Validation split (10% of training data)
  - Batch size: 128
  - Maximum epochs: 20

- **Comprehensive Evaluation**
  - Accuracy, Precision, Recall metrics
  - F1-Score calculation
  - Confusion matrix with heatmap visualization
  - Detailed classification report for all classes
  - Training vs. Validation accuracy and loss plots

## 🔧 Requirements

- Python 3.x
- TensorFlow 2.x
- NumPy
- Matplotlib
- Scikit-learn
- Seaborn
- Jupyter Notebook (for running the notebook)

## 🚀 Installation

1. **Clone or download this repository**

2. **Install the required packages:**

```bash
pip install numpy tensorflow matplotlib scikit-learn seaborn jupyter
```

Alternatively, you can use the following to install specific versions:

```bash
pip install tensorflow>=2.0.0 numpy matplotlib scikit-learn seaborn jupyter
```

## 💻 Usage

### Running the Jupyter Notebook

1. **Navigate to the project directory:**

```bash
cd /path/to/mnist_classifier_keras
```

2. **Launch Jupyter Notebook:**

```bash
jupyter notebook
```

3. **Open the notebook:**
   - In the Jupyter interface, click on `mnist_classifier.ipynb`

4. **Run the cells:**
   - Execute all cells sequentially using `Shift + Enter`
   - Or run all cells at once: `Cell > Run All`

### Running as a Python Script

If you want to convert the notebook to a Python script and run it:

```bash
# Convert notebook to Python script
jupyter nbconvert --to python mnist_classifier.ipynb

# Run the script
python mnist_classifier.py
```

## 📊 Expected Results

The model typically achieves:
- **Test Accuracy**: ~98%
- **Test Precision**: ~98%
- **Test Recall**: ~98%
- **F1-Score**: ~98%

Training usually converges within 10-15 epochs due to early stopping.

## 📈 Visualizations

The notebook generates the following visualizations:

1. **Training History Plots**
   - Training vs. Validation Accuracy over epochs
   - Training vs. Validation Loss over epochs

2. **Confusion Matrix Heatmap**
   - Shows the distribution of predictions vs. true labels
   - Helps identify which digits are commonly misclassified

3. **Classification Report**
   - Precision, Recall, and F1-Score for each digit (0-9)

## 🎯 Project Structure

```
mnist_classifier_keras/
├── mnist_classifier.ipynb          # Main Jupyter notebook
├── MNIST Keras Classifier.md       # Chat conversation history
├── README.md                        # This file
└── Screen Recording 2026-02-15...  # Demo video
```

## 🧠 Model Architecture Details

```
Input Layer (784 neurons)
    ↓
Dense Layer (512 neurons, ReLU activation)
    ↓
Dropout (30%)
    ↓
Dense Layer (512 neurons, ReLU activation)
    ↓
Dropout (30%)
    ↓
Output Layer (10 neurons, Softmax activation)
```

**Total Parameters**: ~670,000 trainable parameters

## 🔍 Key Implementation Details

- **Dropout Regularization**: Prevents overfitting by randomly dropping 30% of neurons during training
- **Early Stopping**: Monitors validation loss and stops training when it stops improving (patience=3)
- **Best Weights Restoration**: Automatically restores the best model weights from training
- **Validation Split**: Uses 10% of training data for validation to monitor overfitting

## 📝 Notes

- The MNIST dataset is automatically downloaded on first run (~11MB)
- Training takes approximately 2-5 minutes on a modern CPU
- GPU acceleration will significantly speed up training if available
- The model uses `%matplotlib inline` for displaying plots in Jupyter notebooks

## 🤝 Contributing

Feel free to fork this project and submit pull requests with improvements such as:
- Convolutional Neural Network (CNN) implementation
- Data augmentation techniques
- Hyperparameter tuning experiments
- Model comparison studies

## 📄 License

This project is open source and available for educational purposes.

## 👤 Author

Created as part of coursework assignments.

---

**Happy Learning! 🎓**
