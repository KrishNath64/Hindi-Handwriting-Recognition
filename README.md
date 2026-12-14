# Handwritten Hindi Character Recognition Using Machine Learning

**DATA 3125 — Data Science Fundamentals | Fall 2026**

## Overview

This project uses machine learning to recognize handwritten Hindi (Devanagari) characters. It compares a linear classifier trained with logistic loss to two convolutional neural networks (CNNs), including one trained with image augmentation. The analysis looks at recognition accuracy and which characters are most commonly confused.

## Dataset

The [Devanagari Handwritten Character Dataset (DHCD)](https://archive.ics.uci.edu/dataset/389/devanagari+handwritten+character+dataset) contains 92,000 grayscale character images across 46 classes. Download the full dataset from UCI. The `Data` folder includes the source details and a small example dataset when exported.

## Files

- `DATA3125_Hindi_Handwriting_Recognition.docx` and `.pdf` — Final research report.
- `Codes/Hindi_Recognition_Code.ipynb` — Python notebook and saved outputs.
- `Graph/` — Sample images and evaluation graphs.
- `Data/` — Dataset source and example files.

## Tools

Python, NumPy, Pandas, Matplotlib, Scikit-learn, PyTorch, and Pillow.

## Running the notebook

Open `Codes/Hindi_Recognition_Code.ipynb` in a Jupyter environment with the listed libraries available. Run the cells from the beginning. The notebook downloads DHCD into `Data/`, trains the models, saves the trained CNN weights to `Codes/`, and generates figures in `Graph/`. The notebook includes outputs from the completed experiments.
