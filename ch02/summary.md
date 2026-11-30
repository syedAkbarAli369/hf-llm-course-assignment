

Chapter 2: Tokenization, Model Architecture, and Inference


1. Tokenization: Translating Text to Numbers
At their core, models cannot read text; they only understand numbers. The tokenizer acts as the translator, splitting a sentence into smaller pieces called tokens (which can be whole words, sub-words, or punctuation) and mapping each token to a unique ID number. It is crucial to use the exact same tokenizer the model was originally trained with—otherwise, it is like ordering food in a language the kitchen doesn't speak. The tokenizer outputs two key components: input_ids (the numerical IDs of the tokens) and the attention_mask.

2. Padding and Attention Masks
When processing multiple sentences of different lengths in a single batch, the shorter sentences are filled with zeros (a process called padding) so all sequences fit into one uniform tensor. The attention_mask is an array of 1s and 0s that tells the model which tokens are real (1) and which are just padding (0), ensuring the model ignores the filler zeros.

3. AutoModel and Hidden States
The AutoModel processes these token IDs and converts them into hidden states—large mathematical vectors representing every token. In our lesson, the output tensor shape was [2, 16, 768], which translates to:

2: Batch size (number of sentences)

16: Sequence length (number of tokens per sentence)

768: Hidden size (the number of numerical values representing each token)
This 768 figure represents the hidden size, which is the exact same concept as the d_model discussed in my TOCI notes.

4. The Task-Specific Head
The raw hidden states are too large and complex to be useful on their own. The "head" is a small set of additional layers attached to the top of the model that compresses these massive hidden states into the specific output required for a task. For example, in sentiment analysis, the head reduces the output down to just 2 numbers—one representing the score for "positive" and the other for "negative."

5. Postprocessing: From Logits to Labels
Those final 2 numbers outputted by the head are called logits. Logits are raw, unbounded scores and are not yet probabilities. To make sense of them, we apply a Softmax function, which converts the logits into percentages that add up to 100%. Finally, the model's label map takes those percentages and translates them into human-readable classifications, such as POSITIVE or NEGATIVE.