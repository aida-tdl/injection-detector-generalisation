# Do fine-tuned prompt-injection detectors generalise?

A learning project to practise LoRA fine-tuning.

**Question:** if I fine-tune a small language model to detect prompt injections, does it still detect attack types it never saw during training, and how often does it flag legitimate text by mistake?

This reproduces a result already reported in prior work; it is not a new method.

## Related work
- PIDS-Bench (arXiv:2609.15017): priority rule for families, variants kept on the same side of the split
- When Benchmarks Lie (arXiv:2602.14161)
- BrowseSafe (arXiv:2511.20597)
- Prompt Injection Detection using DeBERTa-v3 (arXiv:2611.36622)
- An Early Categorization of Prompt Injection Attacks (arXiv:2402.00898)

## Data
[deepset/prompt-injections](https://huggingface.co/datasets/deepset/prompt-injections) (Apache 2.0), not included in this repository.