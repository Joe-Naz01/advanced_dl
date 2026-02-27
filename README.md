# Advanced Deep Learning for NLP

This repository contains an exploration of state-of-the-art Deep Learning architectures implemented in PyTorch. The project demonstrates how different models—ranging from pre-trained Transformers to custom RNNs with Attention—handle NLP tasks like sentiment analysis and next-word prediction.

## Project Overview

The core of this project is a Jupyter Notebook (`advanced_dl.ipynb`) that implements:
1.  **BERT Fine-tuning:** Leveraging `bert-base-uncased` for binary sentiment classification.
2.  **Custom Transformer Encoder:** Building a modular Transformer architecture from scratch to understand text nuances in user reviews.
3.  **RNN with Attention:** Implementing a Recurrent Neural Network with a custom Attention layer to improve context-aware word prediction.

## Key Results
BERT: Successfully predicts sentiments (e.g., "I had a wonderful day!" → Positive).

Transformer: Demonstrates the ability to converge on small datasets for sequence classification.

Attention Mechanism: The RNN with Attention significantly outperformed the standard RNN in predicting the final word of sentences like "The cat sat on the [mat]".

## Environment Setup

To ensure all dependencies (PyTorch, Transformers, etc.) are correctly installed, it is recommended to use **Conda**.

### 1. Create the Environment
Open your terminal or Anaconda Prompt and run the following command to create a new environment named `nlp_advanced`:

### 2. Activate env and install dependencies
```bash
git clone [https://github.com/your-username/advanced_dl.git](https://github.com/your-username/advanced_dl.git)
cd advanced_dl

conda create -n nlp_advanced python=3.11 -y
conda activate nlp_advanced
pip install requirements.txt
