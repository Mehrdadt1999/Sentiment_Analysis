# SnappFood Sentiment Analysis

## Overview

This project focuses on **Sentiment Analysis of Persian customer reviews from SnappFood** using Natural Language Processing (NLP) and Deep Learning techniques.

The main objective is to classify customer reviews into two sentiment categories:

- **Positive (0)**
- **Negative (1)**

Different text representation methods and machine learning / deep learning models are implemented and evaluated to investigate their performance on Persian text classification.

The project includes traditional machine learning approaches as well as Transformer-based models.

## Dataset

The dataset consists of Persian customer reviews collected from SnappFood.

**Dataset characteristics:**

- Language: Persian (Farsi)
- Task: Binary Sentiment Classification
- Classes: Positive and Negative
- Label Mapping:
  - `0`: Positive
  - `1`: Negative

Dataset location: `datasets/`

@article{ParsBERT,
    title={ParsBERT: Transformer-based Model for Persian Language Understanding},
    author={Mehrdad Farahani, Mohammad Gharachorloo, Marzieh Farahani, Mohammad Manthouri},
    journal={ArXiv},
    year={2020},
    volume={abs/2005.12515}
}

## Project Structure

```text
SnappFood-Sentiment-Analysis/
│
├── datasets/
│   └── snappfood
|       ├── train.csv
│       ├── validation.csv
|       └── test.csv
│
├── codes/
│   ├── Sentiment_Analysis.ipynb
|   └── models/
│       └── best_parsbert/
├── requirements.txt
│
└── README.md
```

## Installation

### 1. Create a Virtual Environment

Using Conda:

```bash
conda create -n snappfood-nlp python=3.10
conda activate snappfood-nlp
```

Alternatively, using Python virtual environment:

```bash
python3.10 -m venv venv
source venv/bin/activate
```

On Windows:

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```






