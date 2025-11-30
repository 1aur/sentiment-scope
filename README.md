# SentimentScope  
Transformer-Based Sentiment Analysis — NLP Project

This repository contains my implementation of **SentimentScope**, a transformer-based sentiment analysis project developed in Jupyter Notebook. The goal of this project is to fine-tune a pretrained transformer model to classify IMDB movie reviews as positive or negative, demonstrating the full NLP workflow from preprocessing to model evaluation.

---

## Project Structure

    sentiment-scope/
    ├── SentimentScope_starter.ipynb     # Main notebook containing the full pipeline
    └── README.md                        # Project documentation

---

## How to Run the Project

### 1. Create a virtual environment

    python3 -m venv venv
    source venv/bin/activate        # macOS / Linux
    # venv\Scripts\activate         # Windows (PowerShell)

### 2. Install dependencies

    pip install torch transformers datasets pandas numpy scikit-learn matplotlib jupyter

### 3. Launch Jupyter Notebook

    jupyter notebook

### 4. Open and run the notebook

Inside Jupyter, open:

    SentimentScope_starter.ipynb

Run all cells in order to reproduce preprocessing, training, evaluation, and visualizations.

---

## What This Project Demonstrates

### Data Loading & Preprocessing
- Loading and exploring the IMDB dataset  
- Cleaning and preparing text reviews  
- Tokenizing inputs using a Hugging Face transformer tokenizer  

### Model Training & Evaluation
- Building PyTorch datasets and dataloaders  
- Fine-tuning a transformer model for sentiment classification  
- Tracking training and validation accuracy/loss  
- Evaluating performance on test data  

### Analysis & Visualization
- Generating prediction metrics  
- Plotting accuracy and loss curves  
- Inspecting misclassified examples  

---

## Skills Highlighted
- NLP preprocessing  
- Transformer-based modeling  
- Hugging Face Transformers  
- PyTorch workflows  
- Jupyter Notebook development  
- Model evaluation and interpretation  

---

## Acknowledgments
This project was developed as part of coursework involving NLP and transformer models.  
All implementation, analysis, and experimentation were completed by **Lauren Rodriguez**.
