# Summary-News — Automatic News Summarization

## Introduction

Summary-News is a Natural Language Processing (NLP) project that automatically generates concise and meaningful summaries from news articles. It helps users quickly understand the key information in long news articles without having to read the entire content.

The project uses a Transformer-based sequence-to-sequence model fine-tuned for automatic text summarization. It can also be extended into applications such as news aggregation, personalized news briefings, and research assistance.

## Features

- Automatically generate summaries from news articles.
- Process and preprocess text data using NLP techniques.
- Tokenize and pad input sequences for model training.
- Train and evaluate a Transformer-based summarization model.
- Generate short, informative abstractive summaries.

## Project Structure

```text
Summary-News/
│
├── summary_news.ipynb
│
└── src/
    ├── Data_preprocessing/
    │   └── Data loading and preprocessing
    │
    ├── Tokenization and padding/
    │   └── Text tokenization and padding
    │
    ├── Model/
    │   └── Model definition
    │
    ├── Train/
    │   └── Model training script
    │
    ├── Model Evaluation/
    │   └── Model evaluation script
    │
    ├── Predictive model/
    │   └── Predictive model definition
    │
    └── Test/
        └── Project testing
```

## Model and Dataset

### Base Model

A Transformer-based sequence-to-sequence model fine-tuned for automatic news summarization.

### Input and Tokenization

The input consists of news articles processed using standard subword tokenization. The maximum input length can be configured.

### Dataset

The project uses a preprocessed news summarization dataset from Kaggle:

[Newspaper Text Summarization – CNN/DailyMail Dataset](https://www.kaggle.com/datasets/gowrishankarp/newspaper-text-summarization-cnn-dailymail?select=cnn_dailymail)

### Output

The model generates short abstractive summaries that capture the main information from the original news articles.

## Results

The current reported model evaluation results are:

| Metric | Score |
|---|---:|
| Accuracy | 73.4% |
| Recall | 68.3% |

## Getting Started

1. Clone or download this repository.
2. Open the project in your preferred Python environment.
3. Install the required dependencies.
4. Open `summary_news.ipynb` to explore the original notebook.
5. Run the preprocessing, tokenization, training, and evaluation scripts as needed.

**Note:** Make sure the dataset and required dependencies are available before running the project.

## Future Improvements

- Improve summary quality and model performance.
- Experiment with different Transformer architectures.
- Optimize text preprocessing and tokenization.
- Extend the project into a user-friendly news summarization application.

## Project Goal

The main goal of Summary-News is to make news consumption faster and more convenient by using NLP to extract and summarize the most important information from lengthy articles.
