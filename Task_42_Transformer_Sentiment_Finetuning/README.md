# Task 42 - Transformer Sentiment Model

There is no review text in the data, so the text is the product **`title`**; sentiment classes come from the product rating (see the notebook header).

Label: the Task 30 `recommended` flag with the same train / hold-out split (run Task 30 first). Compared with a TF-IDF + logistic regression baseline on the same titles.

## Method
- DistilBERT by default (`MODEL_NAME`; BERT / RoBERTa selectable, extra checkpoints via `COMPARE_MODELS`)
- **Transfer-learning strategies:** feature extraction (frozen encoder), partial fine-tuning (top layers + head, discriminative learning rates), full fine-tuning; class-weighted loss, warm-up / decay, gradient clipping, early stopping on a validation split
- Hold-out evaluation with a paired bootstrap of the AUC difference vs the baseline
- **Inference efficiency (CPU, one request at a time):** FP32 baseline, shorter sequence length, dynamic INT8 quantization, optional ONNX Runtime FP32 / INT8, LRU cache; p50 / p95 / p99 latency, throughput, size, accuracy cost, latency budget check
- `RealTimeSentiment` serving class (quantized model, cache, batching)

## Setup
`pip install torch transformers` (optional `onnx onnxruntime`); weights download on first run. Without `torch` the notebook still runs the baseline and writes the reports.

## Outputs
- `data/processed/womens_clothing_transformer_predictions.csv`
- `reports/task_42_transfer_learning_comparison.csv`, `task_42_training_history.csv`, `task_42_inference_benchmark.csv`, `task_42_model_comparison.csv`, `task_42_analysis_status.csv`
- `models/task_42_title_sentiment/` (tokenizer, INT8 and FP32 weights, config) when `SAVE_MODEL = True`
