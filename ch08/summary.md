

Chapter 8: Debugging and Getting Help


1. Systematic Debugging
When training breaks, you must learn to debug systematically. Start by reading the Python traceback bottom to top to locate the exact line of the error. Form a hypothesis about what kind of error it is (e.g., shape mismatch, device mismatch) and check it directly.

2. Common Failure Points
The most common places a training pipeline breaks are:

Data and Labels: Incorrect label formats or mismatched lengths.

Tokenization: Issues with padding, truncation, or special tokens.

The Collator: Errors in how batches are assembled.

Shapes and Devices: Tensors on different devices (CPU vs. GPU) or incompatible shapes.

3. Building a Minimal Reproducible Example (MRE)
If you need to ask for help, create a minimal reproducible example. This is a small, self-contained script that reproduces the error. When posting on forums or GitHub issues, always include the MRE, the full traceback, and your environment details (library versions, OS).