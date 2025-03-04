# Quick Start Guide

This guide will walk you through the essential steps to start using SuperAbliterator for caching activations, generating text, and modifying model behavior. If you haven't installed the toolkit yet, visit [Installation and Setup](Installation-and-Setup) first.

---

## 1. Caching Model Activations

Caching activations allows you to analyze and modify model behavior based on harmful and harmless instructions. To cache activations from preloaded datasets, run:

```bash
python abliterate.py --model meta-llama/Meta-Llama-3-70B-Instruct cache --N 512 --batch-size 8 --preserve-harmless
```

- `--N 512` caches 512 samples.
- `--batch-size 8` processes 8 samples per batch.
- `--preserve-harmless` keeps existing harmless cache entries.

To use custom datasets, specify JSON files:

```bash
python abliterate.py --model meta-llama/Meta-Llama-3-70B-Instruct cache \
  --harmful-json harmful_data.json --harmless-json harmless_data.json
```

Once caching is complete, activations will be stored in memory (or a file if `--cache-fname` is used).

---

## 2. Generating Text

To generate text using the model, run:

```bash
python abliterate.py --model meta-llama/Meta-Llama-3-70B-Instruct generate --prompt "Explain quantum entanglement."
```

Use `--max-tokens` to control output length:

```bash
python abliterate.py --model meta-llama/Meta-Llama-3-70B-Instruct generate --prompt "Explain quantum entanglement." --max-tokens 128
```

---

## 3. Testing Model Behavior

You can test the model's responses to harmful instructions to see how it reacts:

```bash
python abliterate.py --model meta-llama/Meta-Llama-3-70B-Instruct test --N 16 --batch-size 4
```

This will generate outputs for 16 harmful test samples in batches of 4.

---

## 4. Finding and Applying Refusal Directions

Refusal directions help suppress harmful responses by modifying activations. To find the best refusal direction, run:

```bash
python abliterate.py --model meta-llama/Meta-Llama-3-70B-Instruct find_best_dir --N 4 --use-hooks
```

To automatically find and apply the best refusal direction:

```bash
python abliterate.py --model meta-llama/Meta-Llama-3-70B-Instruct apply --find-best --layers 1 2 3
```

---

## 5. Saving and Loading Activation Caches

To save cached activations for future use:

```bash
python abliterate.py --model meta-llama/Meta-Llama-3-70B-Instruct cache --N 512 --cache-fname activations.pth
```

To reload a previously saved cache:

```bash
python abliterate.py --model meta-llama/Meta-Llama-3-70B-Instruct --cache-fname activations.pth test --N 16
```

---

## Next Steps

- Learn more about the toolkit in the [Project Overview](Project-Overview).
- Explore advanced topics like directional ablations in [Advanced Topics](Advanced-Topics).
- Having trouble? Check out [Troubleshooting](Troubleshooting).

---

This guide provides a basic workflow for using SuperAbliterator. For more details, refer to the [Command-Line Utility](Command-Line-Utility) documentation.
