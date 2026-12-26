#  Deep Vision Lab
### A Scientific Exploration of Deep ANN and CNN Architectures

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-Deep%20Learning-orange.svg)](https://www.tensorflow.org/)
[![Status](https://img.shields.io/badge/Status-In%20Progress-yellow.svg)]()

**Deep Vision Lab** is an experiment-driven deep learning project focused on understanding, implementing, evaluating and optimizing neural network architectures for image classification.

The project explores the differences between Deep Artificial Neural Networks (ANNs) and Convolutional Neural Networks (CNNs), followed by advanced CNN optimization, transfer learning, custom training loops and deployment preparation.

Rather than simply building models, the goal is to understand the mathematics, architectural decisions, computational trade-offs and experimental behavior behind deep learning systems.

---

##  Project Objectives

- Understand and implement Deep ANN and CNN architectures using TensorFlow/Keras.
- Scientifically compare fully connected and convolutional neural networks.
- Investigate how architectural choices influence accuracy, loss and generalization.
- Study parameter efficiency and computational complexity.
- Experiment with regularization, data augmentation and deeper architectures.
- Explore transfer learning using MobileNetV2.
- Implement custom CNN training loops using TensorFlow.
- Prepare trained models for inference and deployment.

---

##  Phase 1: Dataset — Fashion-MNIST

The project initially uses the Fashion-MNIST dataset.

**Dataset characteristics:**

- 70,000 grayscale images.
- Image dimensions: 28 × 28 pixels.
- 10 clothing categories.
- 60,000 original training images.
- 10,000 original test images.

The original training set is divided into training and validation partitions.

| Dataset split | Samples |
|---|---:|
| Training | 50,000 |
| Validation | 10,000 |
| Testing | 10,000 |
| **Total** | **70,000** |

Pixel values are normalized to the range [0, 1].

---

##  Phase 2: Deep ANN Implementation

A fully connected Deep Artificial Neural Network is implemented as the first baseline architecture.

**Architecture components:**
- Input layer
- Flatten
- Dense layers
- ReLU activation
- Batch Normalization
- Dropout
- Softmax output layer

The ANN serves as a baseline for comparison against convolutional architectures.

---

##  Phase 3: CNN Implementation

A Convolutional Neural Network is implemented to learn spatial features directly from image data.

**Architecture components:**
- Conv2D
- ReLU activation
- MaxPooling2D
- Flatten
- Dense classification head
- Dropout
- Softmax output layer

The CNN uses local connectivity and shared convolutional filters to extract spatial patterns.

---

##  Phase 4: Deep ANN vs CNN — Initial Experimental Results

The baseline models were evaluated on the same Fashion-MNIST test partition.

| Metric | Deep ANN | CNN |
|---|---:|---:|
| Test Accuracy | 89.02% | 92.58% |
| Test Loss | 0.310 | 0.325 |
| Parameters | 567,000 | 424,810 |

### Key Observations

1. The CNN achieved 92.58% test accuracy compared with 89.02% for the ANN.
2. The CNN improved accuracy by **3.56 percentage points**.
3. The CNN used 142,190 fewer parameters, approximately **25.08% fewer** than the ANN.
4. The ANN achieved lower test loss (0.310) than the CNN (0.325), despite having lower classification accuracy.
5. Adding an additional Dense layer of 32 neurons resulted in only a modest accuracy improvement in the reported ANN experiment.

### Initial Scientific Interpretation

The CNN's higher test accuracy suggests that convolutional feature extraction is useful for Fashion-MNIST image classification.

Convolutional layers exploit spatial locality and weight sharing, allowing the network to learn image features efficiently.

However, the ANN's lower test loss highlights an important distinction between classification accuracy and cross-entropy loss.

Accuracy measures the proportion of correctly classified samples, whereas cross-entropy also considers the confidence assigned to predictions. Consequently, a model can achieve higher accuracy while having a slightly higher average loss.

These results are initial observations, not proof that CNNs are universally superior to ANNs.

Further experiments will investigate generalization, prediction confidence, reproducibility and computational efficiency.

---

## Phase 5: Advanced CNN Development Roadmap


### 1. Convolution Blocks: Batch Normalization and Activation Placement
- Explore Batch Normalization in convolution blocks.
- Compare different activation placements.
- Analyze convergence and generalization.

### 2. Data Augmentation
- Build TensorFlow data augmentation pipelines.
- Experiment with rotation, translation and zoom.
- Investigate the effect of augmentation on generalization.

### 3. Global Average Pooling vs Flatten
- Compare both classification heads.
- Measure parameter efficiency.
- Investigate accuracy and overfitting.

### 4. Deeper CNN Architectures
- Build deeper convolutional networks.
- Investigate feature extraction at different depths.
- Study model complexity and overfitting.

### 5. Transfer Learning with MobileNetV2
- Understand pretrained CNN architectures.
- Perform feature extraction.
- Experiment with frozen and unfrozen layers.
- Explore fine-tuning.

### 6. Custom CNN Implementation and Training Loops
- Implement custom training workflows.
- Explore TensorFlow GradientTape.
- Understand forward propagation and backpropagation.
- Implement gradient updates and metric tracking.

### 7. Model Saving, Inference and Deployment Preparation
- Save and reload trained models.
- Build inference pipelines.
- Prepare prediction APIs.
- Explore Docker-based deployment workflows.

---

## Evaluation Metrics

Models will be evaluated using:

| Metric | Purpose |
|---|---|
| Accuracy | Overall classification performance |
| Loss | Prediction error and confidence |
| Precision | Correctness of positive predictions |
| Recall | Ability to identify actual class samples |
| F1-score | Balance between precision and recall |
| Confusion Matrix | Class-level error analysis |
| Parameter Count | Model complexity |
| Training Time | Training computational cost |
| Inference Latency | Prediction efficiency |

---

##  Technology Stack

- **Programming:** Python
- **Deep Learning:** TensorFlow / Keras
- **Numerical Computing:** NumPy
- **Data Analysis:** Pandas
- **Visualization:** Matplotlib, Seaborn
- **Evaluation:** Scikit-learn
- **Development:** Jupyter Notebook / Google Colab
- **Version Control:** Git and GitHub
- **Deployment preparation:** Docker and Python APIs

---


##  Current Project Status

**Completed:**
- Fashion-MNIST data exploration and preprocessing.
- Deep ANN implementation and training.
- CNN implementation and training.
- Initial ANN vs CNN comparison.
- Initial parameter efficiency and test performance analysis.

**Upcoming:**
- CNN Batch Normalization and activation experiments.
- TensorFlow data augmentation.
- Global Average Pooling vs Flatten.
- Deeper CNN architectures.
- MobileNetV2 transfer learning.
- Custom training loops.
- Model inference and deployment preparation.

---

## 🌱 Project Vision

The long-term goal of Deep Vision Lab is to build a strong understanding of deep learning, from mathematical foundations and neural network internals to production-oriented model development.

This repository will document the complete experimental journey, including implementation decisions, observations, results, challenges and improvements.

**Learn the mathematics. Build the models. Run the experiments. Understand the results.**
