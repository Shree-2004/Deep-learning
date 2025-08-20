# MLP from Scratch (NumPy)

This project implements a **Multi-Layer Perceptron (MLP)** for binary classification using only **NumPy**.  
It covers forward propagation, backpropagation, weight updates, and evaluation — all coded from scratch without deep learning frameworks.  

---

## Features
- Custom dataset generator (2D Gaussian blobs).  
- MLP with two hidden layers (`64 → 64 → num_classes`).  
- ReLU activation, Softmax output, and Cross-Entropy loss.  
- Backpropagation and gradient descent with L2 regularization.  
- Training/validation split and accuracy tracking.  

---

## How to Run
```bash
# Clone the repo
git clone https://github.com/<your-username>/mlp-numpy.git
cd mlp-numpy

# Run the script
python mlp_numpy.py
```

---

## Example Output
```
epoch  200 | loss 0.3214 | train_acc 0.915 | val_acc 0.903
epoch  400 | loss 0.2025 | train_acc 0.948 | val_acc 0.940
...
Final val accuracy: 0.947
```

---

## Requirements
- Python 3.8+  
- NumPy  

Install dependencies:
```bash
pip install numpy
```

---

## Learning Purpose
This project is intended for learning how neural networks work internally:
- Forward and backward passes.  
- Gradient computation.  
- Training loop from scratch.  
