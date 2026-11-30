

Chapter 7: Classical NLP Tasks


1. The Shared Training Loop
All common NLP tasks share the same underlying Trainer loop. What changes between tasks are three things: the model head, the label shape, and the evaluation metric.

2. Task-Specific Heads and Metrics

Sequence Classification: Uses a classification head (e.g., AutoModelForSequenceClassification). Metrics: Accuracy, F1.

Token Classification (NER): Uses a token classification head. Relies on fast tokenizer word IDs and offsets. Metrics: Precision, Recall, F1 (seqeval).

Question Answering: Uses a question-answering head. Also relies on offsets to extract the answer span.

Masked Language Modeling (MLM): Used for pretraining (like BERT). Metric: Perplexity.

Causal Language Modeling (CLM): Used for pretraining (like GPT). Metric: Perplexity.

3. Sequence-to-Sequence Tasks
For tasks like summarization and translation, you use an encoder-decoder model with Seq2SeqTrainer. The evaluation metrics here are generation-based, such as ROUGE (for summarization) and BLEU (for translation).

4. Custom Loss Functions and Data Collators
The chapter also covers advanced techniques like using a custom loss function (e.g., for domain adaptation) and writing custom data collators for specific preprocessing needs.