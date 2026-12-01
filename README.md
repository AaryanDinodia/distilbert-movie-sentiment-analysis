# distilbert-movie-sentiment-analysis
A Natural Language Processing project that fine-tunes DistilBERT to classify movie reviews as Positive or Negative using the IMDB dataset.

## Objective
To understand how fine-tuning adapts a pretrained Transformer model to a specific NLP task and compare its performance before and after training.

## Dataset
Dataset: IMDB Movie Reviews

Total samples: 1,000

Positive reviews: 500

Negative reviews: 500

Training samples: 800

Testing samples: 200

## Model and Technologies
Model: distilbert-base-uncased

Framework: PyTorch

Hugging Face Transformers

Hugging Face Datasets

Scikit-learn

Google Colab (Tesla T4 GPU)

## Methodology
Loaded and sampled 1,000 balanced movie reviews.

Split the dataset into 80% training and 20% testing.

Tokenized reviews using the DistilBERT tokenizer.

Loaded pretrained DistilBERT with a binary classification head.

Evaluated baseline accuracy before fine-tuning.

Fine-tuned the model for one epoch using AdamW.

Evaluated the model on the same held-out test set.

Saved the fine-tuned model and tokenizer.

## Results

| Metric | Accuracy |
|---|---:|
| Before fine-tuning | 50% |
| After fine-tuning | 83% |
| Improvement | +33 percentage points |

The model achieved 83% accuracy on the 200-review test set after one epoch of fine-tuning.

## How to Run
1.Open the notebook in Google Colab.

2.Install the required libraries.

3.Run the cells sequentially.

4.The notebook downloads the IMDB dataset and pretrained DistilBERT checkpoint.

## What I Learned?
I learned how a pretrained Transformer model can be adapted to a specific classification task through fine-tuning. I also gained practical experience with tokenization, attention masks, GPU-based training, backpropagation and model evaluation.

## Future Improvements
Experiment with additional training epochs.

Increase the training dataset size.

Compare different learning rates.

Evaluate precision, recall and F1-score.

Build a simple user interface for live predictions.

