# Adversarial Defense via Adversarial Training

## Overview

This project demonstrates a fundamental defense mechanism against adversarial attacks in machine learning: **Adversarial Training**.

Adversarial attacks are a technique used to fool machine learning models by providing deceptive input. This notebook shows how to make a model more robust to these attacks by intentionally training it on a mix of clean and "adversarial" data.

The code implements a simple noise-based attack to generate adversarial examples and then uses them to train a Logistic Regression model.

## How It Works

The script follows these key steps:

1.  **Data Generation**: A synthetic dataset is created using `sklearn.datasets.make_classification`.
2.  **Adversarial Attack**: A simple function, `generate_adversarial_examples`, adds random noise to the training data to create adversarial samples.
3.  **Adversarial Training**: The original clean training data is combined with the newly created adversarial examples.
4.  **Model Training**: A `LogisticRegression` model is trained on this combined (augmented) dataset.
5.  **Evaluation**: The trained model's performance is evaluated on two separate test sets:
    * The original, clean test data.
    * An adversarial test set, created by adding noise to the clean test data.

The goal is to show that the accuracy of the adversarially trained model remains high on both clean and adversarial data, indicating its improved robustness.

## Dependencies

* Python 3
* NumPy
* Scikit-learn

## Usage

To run this demonstration, execute the cells in the `code.ipynb` Jupyter Notebook.

```bash
# Ensure you have the required libraries installed
pip install numpy scikit-learn jupyter