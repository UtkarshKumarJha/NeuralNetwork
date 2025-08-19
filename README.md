🧠 MNIST Neural Network from Scratch

This project implements a feedforward neural network to classify handwritten digits from the MNIST dataset
. Unlike common deep learning frameworks, this implementation is built entirely from scratch using NumPy, making it a great educational project to understand forward propagation, backpropagation, and weight updates.

⚙️ Requirements

Python 3.8+
Jupyter Notebook
NumPy
Pandas
scikit-learn (optional, for train/validation split)

📊 Dataset

Training Data (mnist_train.csv): 60,000 rows × 785 columns
Column 0 = Digit label (0–9)
Columns 1–784 = Pixel values (28×28 image flattened)
Test Data (mnist_test.csv): 28,000 rows × 784 columns
Only pixel values (no labels)

🛠️ Features

Custom forward propagation and backpropagation implementation
Activation functions: ReLU and Softmax
Cross-entropy loss
Accuracy evaluation on validation split
Generates predictions for Kaggle submission

🏆 Results

Training accuracy: ~93% 

📚 Learning Outcomes

Understanding how neural networks process data
Implementing forward and backward propagation
Training a model without high-level ML libraries
Preparing Kaggle-compatible submissions

🔮 Future Improvements

Add more hidden layers
Implement learning rate schedules
Try different activation functions
Add regularization (Dropout / L2)
Vectorize more operations for speedup
