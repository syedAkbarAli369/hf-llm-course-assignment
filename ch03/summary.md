

Chapter 3: Fine-Tuning Models with the Trainer API


1. Preparing the Data
The first step is loading a dataset—in this chapter, we use the MRPC dataset, which consists of sentence pairs. Every sentence is passed through the tokenizer. To ensure efficiency, we use a data collator, which dynamically pads each batch as it is fed to the model. This ensures that all sentences within a specific batch have the same length, rather than padding the entire dataset to the length of the longest sentence.

2. Configuring Training Arguments
The TrainingArguments class holds all the hyperparameter settings for training. The only strictly required argument is an output directory to save the model and its checkpoints. Fortunately, everything else comes with sensible, working defaults, meaning you can start training with minimal configuration.

3. Loading the Model and Classification Head
We load the pretrained BERT body and attach a fresh classification head on top of it. During this step, the system will output a warning—this is completely normal. It happens because the original, pretrained head was intentionally thrown away and replaced. BERT was not originally pretrained for classifying sentence pairs, so the new head must be trained from scratch for our specific task.

4. Training with the Trainer
The Trainer API simplifies the training loop significantly. You simply hand the Trainer the model, the processed dataset, the tokenizer, and the TrainingArguments, and then call trainer.train().

5. Measuring Performance
By default, the Trainer only reports "loss," which is a mathematical metric that isn't very meaningful to humans. To get useful insights, we must set an evaluation strategy and provide a compute_metrics function. This function allows the Trainer to report accuracy and F1 scores during evaluation.

6. Advanced Techniques
The chapter then revisits the entire pipeline but uses a hand-written PyTorch training loop instead of the Trainer API. It also covers extra optimization tricks, such as mixed precision training (to speed up computation) and how to read learning curves to diagnose model performance.