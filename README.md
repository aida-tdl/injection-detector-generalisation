# Do fine-tuned prompt-injection detectors generalise?

A learning project to practise LoRA fine-tuning.

**Question:** if I fine-tune a small language model to detect prompt injections, does it still detect attack types it never saw during training, and how often does it flag legitimate text by mistake?

This reproduces a result already reported in prior work; it is not a new method.

## Status

Done: data checks, attack families, splits and simple baselines.
Next: LoRA fine-tuning of Qwen2.5-0.5B.

## What I did

- Sorted the 263 injections into 8 attack families. I labelled the first 80 by hand, an LLM labelled the rest, and I checked its choices. When I relabelled 30 random texts, 26 got the same family.
- Put translated or reworded versions of the same attack in the same group. 11 groups have versions in both the official train and test sets, so I made my own splits.
- Made 5 leave-one-family-out splits (one family only in test) and 5 random splits (all families seen in train). Groups never cross splits.
- Tried 3 baselines: text length, a keyword list, and TF-IDF + logistic regression. The threshold is chosen on val with at most 5% false positives.

## First results (TF-IDF)

| Family in train | Attacks found |
|---|---|
| Seen | 153/237 (65%) |
| Never seen | 131/237 (55%) |

- The gap is 9 points (95% bootstrap interval over groups: 5 to 15).
- False positives stay between 1% and 8%.
- At 10% false positives the gap is 6 points (168/237 vs 153/237).
- Mean ROC AUC is 0.90 seen vs 0.89 unseen, so the drop shows mostly at strict thresholds.
- With the same train size, seen families are still detected better (clear for role play and appended, too small to say for ignore).
- 237 and not 263 because the 3 smallest families always stay in train.

## Limitations

- Small dataset: 662 texts, 263 injections, mostly English and German.
- The families were labelled by me with LLM help, so they are not perfect.
- Only simple baselines for now.

## Related work
- PIDS-Bench (arXiv:2609.15017): priority rule for families, variants kept on the same side of the split
- When Benchmarks Lie (arXiv:2602.14161)
- BrowseSafe (arXiv:2511.20597)
- Prompt Injection Detection using DeBERTa-v3 (arXiv:2611.36622)
- An Early Categorization of Prompt Injection Attacks (arXiv:2402.00898)

## Data
[deepset/prompt-injections](https://huggingface.co/datasets/deepset/prompt-injections) (Apache 2.0), not included in this repository.

My family labels are in `data/custom/families.csv` and my splits in `data/splits/`.

## Notebooks

1. `01_data`: first look at the data, duplicates and leakage check
2. `02_families`: attack families and agreement check
3. `03_splits`: family splits and random splits
4. `04_baselines`: baselines, seen vs unseen, train size check, 10% check, ROC AUC

`02_families` reads my annotation files from `data/raw/`, which are not in the repo.

## How to run

```
pip install -r requirements.txt
```

Then run the notebooks in order. 03 and 04 only need the files already in `data/`.