

Chapter 6: The Tokenizers Library


1. Inside the Tokenizer
This chapter opens up the AutoTokenizer you used earlier. A fast tokenizer operates in four stages: normalization (cleaning text), pre-tokenization (splitting into words), subword model (applying BPE, WordPiece, or Unigram), and post-processing (adding special tokens).

2. Subword Algorithms
You learn about three main subword tokenization algorithms:

Byte-Pair Encoding (BPE): Used by GPT models, it iteratively merges the most frequent pairs of characters.

WordPiece: Used by BERT, it builds a vocabulary by maximizing the likelihood of the training data.

Unigram: Used by models like T5, it starts with a large vocabulary and prunes it down.

3. Training a New Tokenizer
You can train a brand-new tokenizer on your own corpus using train_new_from_iterator(). This is crucial when working with domain-specific language (e.g., code or medical text) where a pretrained tokenizer might be inefficient. The chapter demonstrates training a tokenizer on Python code, which significantly reduces the token count.

4. Fast Tokenizers' Special Powers
Fast tokenizers provide offsets (mapping tokens back to their original character positions in the text) and word IDs. These are essential for token-level tasks like Named Entity Recognition (NER) and Question Answering, where you need to highlight specific parts of the input text.