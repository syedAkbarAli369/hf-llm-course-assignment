

ISSUES IN THE CERTIFICATE PAGE 
ON THIS PAGE https://huggingface.co/learn/llm-course/en/chapter11/7 
WHEN I AM HITTING ON SUBMIT BUTTON I AM GETTING THIS "SUBMITTING ANSWERS TO HUB PLEASE WAIT" EVERYTIME

Chapter 11: Fine-Tuning Large Language Models


1. Supervised Fine-Tuning (SFT)
This chapter distinguishes task fine-tuning (adding a classifier head) from Supervised Fine-Tuning (SFT) , where a generative model learns to follow instructions. You use the SFTTrainer from the trl library to fine-tune models on instruction-response pairs.

2. Parameter-Efficient Fine-Tuning (PEFT)
To train massive models on limited hardware, you use PEFT techniques like LoRA (Low-Rank Adaptation). LoRA freezes the original model weights and injects small, trainable low-rank matrices, drastically reducing memory usage. This is often combined with 4-bit quantization (via bitsandbytes) for further memory savings.

3. Evaluation Strategies
You learn to evaluate fine-tuned models on automated benchmarks:

MMLU: Measures general knowledge.

GSM8K: Measures mathematical reasoning.

HumanEval: Measures coding ability.