# DEEP LEARNING LAB – EXPERIMENTS

## Student Details

| Field | Details |
|---|---|
| **Name** | Anunay Chhapre |
| **Registration Number** | 24BAI10425 |
| **Subject** | Deep Learning (CSA3007) |
| **Slot** | A21 + A22 + A23 |

---

## About This Repository

This repository contains five Deep Learning laboratory experiments implemented using Python, TensorFlow, Keras, Scikit-learn and Google Colab.

The experiments cover Artificial Neural Networks (ANN), image recognition, text classification, regression, multiclass classification and hyperparameter tuning.

## Technologies Used

- Python
- Google Colab
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

---

# List of Experiments

## Experiment 1: Handwritten Digit Recognition Using ANN

**Objective:** Develop an Artificial Neural Network model to recognize handwritten digits from 0 to 9.

**Dataset:** MNIST Dataset

**Concepts Used:**
- Input, Hidden and Output Layers
- Activation Functions
- ReLU and Softmax
- Backpropagation
- Model Training and Evaluation

**Implementation:**

An ANN model is developed using the MNIST dataset containing 60,000 training images and 10,000 testing images. Each image has dimensions of 28 × 28 pixels.

The images are normalized and passed through hidden layers to predict the corresponding handwritten digit.

**Expected Output:**
- Handwritten digit visualization.
- Predicted digit classification.
- Model accuracy.
- Training performance.

---

## Experiment 2: Email Spam Classification Using ANN

**Objective:** Develop an ANN model to classify messages as spam or non-spam.

**Dataset:** SMS Spam Collection Dataset

**Concepts Used:**
- Data Preprocessing
- Text Feature Extraction
- TF-IDF Vectorization
- ANN Classification
- ReLU and Sigmoid Activation
- Binary Cross-Entropy
- Confusion Matrix
- Accuracy, Precision and Recall

**Implementation:**

The SMS Spam Collection dataset is used to train an ANN model. Text messages are converted into numerical features using TF-IDF vectorization.

The ANN uses a sigmoid output layer to classify messages into two categories:

- Spam (1)
- Ham / Non-Spam (0)

**Expected Output:**
- Spam and non-spam predictions.
- Confusion matrix.
- Accuracy.
- Precision and Recall.

---

## Experiment 3: House Price Prediction Using ANN

**Objective:** Predict house prices based on different input features using an Artificial Neural Network.

**Dataset:** California Housing Dataset

**Concepts Used:**
- ANN Regression
- Feature Scaling
- ReLU Activation
- Linear Activation
- Mean Squared Error (MSE)
- Adam Optimizer
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

**Implementation:**

The California Housing dataset is used to train an ANN regression model. The input features are scaled using StandardScaler.

The model uses hidden layers with ReLU activation and a linear output layer to predict continuous house prices.

**Expected Output:**
- Predicted house prices.
- Actual vs Predicted price comparison.
- MAE and RMSE values.
- Training loss graph.

---

## Experiment 4: Multiclass Flower Classification Using ANN

**Objective:** Classify flowers into different species using an Artificial Neural Network.

**Dataset:** Iris Dataset

**Concepts Used:**
- Multiclass Classification
- One-Hot Encoding
- Softmax Activation
- ReLU Activation
- Categorical Cross-Entropy
- Adam Optimizer
- Classification Accuracy
- Confusion Matrix

**Implementation:**

The Iris dataset contains 150 flower samples belonging to three species:

1. Setosa
2. Versicolor
3. Virginica

An ANN model is trained using four input features: sepal length, sepal width, petal length and petal width.

The Softmax activation function is used in the output layer to predict the flower species.

**Expected Output:**
- Predicted flower species.
- Actual vs Predicted comparison.
- Classification accuracy.
- Confusion matrix.
- Training accuracy graph.

---

## Experiment 5: Effect of Hidden Layers and Hyperparameters on ANN Performance

**Objective:** Study how ANN architecture and hyperparameters affect model performance.

**Dataset:** Breast Cancer Wisconsin Dataset

**Concepts Used:**
- Number of Hidden Layers
- Number of Neurons
- Learning Rate
- Batch Size
- Epochs
- Dropout
- Overfitting and Underfitting
- Accuracy and Loss Curves

**Implementation:**

Different ANN configurations are created and trained using the Breast Cancer Wisconsin dataset.

Five configurations are compared by changing the number of hidden layers, neurons, learning rate, batch size, epochs and dropout rate.

The performance of each configuration is evaluated using test accuracy and loss.

**Expected Output:**
- Comparison of different ANN configurations.
- Accuracy comparison table.
- Training and validation accuracy curves.
- Training and validation loss curves.
- Identification of overfitting and underfitting.

---

## Learning Outcomes

After completing these experiments, the following concepts were learned:

- Understanding the basic architecture of Artificial Neural Networks.
- Implementing ANN models using TensorFlow and Keras.
- Performing data preprocessing and feature extraction.
- Understanding classification and regression problems.
- Applying different activation and loss functions.
- Training models using backpropagation and Adam optimizer.
- Evaluating models using accuracy, precision, recall, MAE and RMSE.
- Understanding the effects of hyperparameters on ANN performance.
- Identifying overfitting and underfitting using learning curves.

---

## Conclusion

These five experiments demonstrate the practical implementation of Artificial Neural Networks for different Deep Learning applications, including handwritten digit recognition, spam classification, house price prediction, flower classification and hyperparameter optimization.

Through these experiments, practical knowledge of ANN architecture, model training, evaluation techniques and performance optimization was gained.

---

**Submitted By:** Anunay Chhapre  
**Registration Number:** 24BAI10425  
**Subject:** Deep Learning (CSA3007)  
**Slot:** A21 + A22 + A23

**Tools Used:** Python | TensorFlow | Keras | Scikit-learn | Google Colab
