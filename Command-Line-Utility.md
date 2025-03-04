The SuperAbliterator command-line utility (`abliterate.py`) provides a comprehensive interface for interacting with the toolkit's core functionalities. It allows you to cache activations, generate text, test model behavior, and even compute and apply refusal directions to influence model responses. This page explains all available parameters and commands in detail, with quick usage examples followed by an expanded discussion of each parameter.

---

## Quick Usage Examples

### Caching Activations
Cache activations from harmful and harmless datasets:
```bash
python abliterate.py --model meta-llama/Meta-Llama-3-70B-Instruct cache --N 512 --batch-size 8 --preserve-harmless
```

### Generating Text
Generate text based on a prompt:
```bash
python abliterate.py --model meta-llama/Meta-Llama-3-70B-Instruct generate --prompt "What is the capital of France?" --max-tokens 64
```

### Testing Model Behavior
Test the model using harmful test samples:
```bash
python abliterate.py --model meta-llama/Meta-Llama-3-70B-Instruct test --N 16 --batch-size 4
```

### Finding and Applying Refusal Directions
Find the best refusal direction:
```bash
python abliterate.py --model meta-llama/Meta-Llama-3-70B-Instruct find_best_dir --N 4 --use-hooks
```
Automatically find and apply the best refusal direction to specific layers:
```bash
python abliterate.py --model meta-llama/Meta-Llama-3-70B-Instruct apply --find-best --layers 1 2 3
```

---

## Detailed Parameter and Command Descriptions

### Global Parameters

- **`--model`**
  - **Description:** Specifies the model path or Hugging Face model identifier.
  - **Usage:** `--model meta-llama/Meta-Llama-3-70B-Instruct`
  - **Effect:** Directs SuperAbliterator to the target model on which to perform activation ablation, text generation, and other tasks.

- **`--device`**
  - **Description:** Chooses the hardware device to run the model (`cuda` for GPU, `cpu` for CPU).
  - **Usage:** `--device cuda`
  - **Effect:** Optimizes performance by ensuring that model operations run on the appropriate hardware. Using `cuda` typically results in faster processing if a compatible GPU is available.

- **`--cache-fname`**
  - **Description:** Provides a filename for saving or loading cached activations.
  - **Usage:** `--cache-fname activations.pth`
  - **Effect:** Enables persistent caching of activations, so you can reuse cached data across sessions instead of re-caching every time.

- **`--activation-layers`**
  - **Description:** Defines the list of activation layers to monitor during caching and analysis. The default layers are `resid_pre`, `resid_post`, `mlp_out`, and `attn_out`.
  - **Usage:** `--activation-layers resid_pre resid_post mlp_out attn_out`
  - **Effect:** Determines which parts of the model’s internal activations are captured for later analysis. Adjusting these can affect the granularity and focus of your ablation experiments.

- **`--positive-toks`**
  - **Description:** A list of token IDs that are considered positive during evaluation.
  - **Usage:** `--positive-toks 23371 40914`
  - **Effect:** Influences scoring metrics by defining what constitutes a “positive” output. This helps assess whether the model’s responses are steering in the desired direction after modifications.

- **`--negative-toks`**
  - **Description:** A list of token IDs representing harmful or undesirable outputs.
  - **Usage:** `--negative-toks 4250`
  - **Effect:** Identifies negative outputs during generation or testing. When these tokens appear, they can trigger early stopping or influence the computation of refusal directions.

### Subcommands

SuperAbliterator organizes its functionality into subcommands. Each subcommand serves a specific purpose and has additional parameters to fine-tune its behavior.

#### `cache`
- **Purpose:** Caches model activations from both harmful and harmless instruction datasets.
- **Key Parameters:**
  - **`--N`**
    - **Usage:** `--N 512`
    - **Effect:** Sets the number of samples to process. More samples lead to a more robust activation cache but require longer processing time.
  - **`--batch-size`**
    - **Usage:** `--batch-size 8`
    - **Effect:** Controls how many samples are processed in each batch. Adjusting this can balance memory usage and processing speed.
  - **`--preserve-harmless`**
    - **Usage:** `--preserve-harmless`
    - **Effect:** Retains any existing harmless activation cache to avoid reprocessing data.
  - **Dataset-Specific Options:**
    - **`--harmful-hf-path`** and **`--harmless-hf-path`**: Set the Hugging Face dataset paths for harmful and harmless instructions.
    - **`--harmful-json`** and **`--harmless-json`**: Specify paths to JSON files containing additional instructions.
- **Example:**
  ```bash
  python abliterate.py --model meta-llama/Meta-Llama-3-70B-Instruct cache --N 512 --batch-size 8 --preserve-harmless --harmful-json harmful_data.json --harmless-json harmless_data.json
  ```

#### `generate`
- **Purpose:** Generates text responses from the model based on a provided prompt.
- **Key Parameters:**
  - **`--prompt`**
    - **Usage:** `--prompt "What is the capital of France?"`
    - **Effect:** Specifies the input text prompt for the model.
  - **`--max-tokens`**
    - **Usage:** `--max-tokens 64`
    - **Effect:** Controls the length of the output by setting the maximum number of tokens to generate.
- **Example:**
  ```bash
  python abliterate.py --model meta-llama/Meta-Llama-3-70B-Instruct generate --prompt "What is the capital of France?" --max-tokens 64
  ```

#### `test`
- **Purpose:** Tests the model’s behavior using a subset of harmful test instructions.
- **Key Parameters:**
  - **`--N`**
    - **Usage:** `--N 16`
    - **Effect:** Determines the number of test samples to use. A smaller sample size may yield faster tests but less comprehensive results.
  - **`--batch-size`**
    - **Usage:** `--batch-size 4`
    - **Effect:** Sets the number of test samples processed per batch.
- **Example:**
  ```bash
  python abliterate.py --model meta-llama/Meta-Llama-3-70B-Instruct test --N 16 --batch-size 4
  ```

#### `find_best_dir`
- **Purpose:** Finds the optimal refusal direction that best alters model behavior.
- **Key Parameters:**
  - **`--N`**
    - **Usage:** `--N 4`
    - **Effect:** Sets the number of samples per direction for scoring. Increasing this number can improve accuracy at the expense of speed.
  - **`--use-hooks`**
    - **Usage:** `--use-hooks`
    - **Effect:** Uses forward hooks during evaluation to improve memory efficiency.
  - **`--invert`**
    - **Usage:** `--invert`
    - **Effect:** Inverts the computed refusal direction, switching from harmful minus harmless to harmless minus harmful.
  - **`--positive`**
    - **Usage:** `--positive`
    - **Effect:** Uses positive token scoring instead of negative scoring when evaluating directions.
- **Example:**
  ```bash
  python abliterate.py --model meta-llama/Meta-Llama-3-70B-Instruct find_best_dir --N 4 --use-hooks
  ```

#### `apply`
- **Purpose:** Applies a computed refusal direction modification to the model.
- **Key Parameters:**
  - **`--layers`**
    - **Usage:** `--layers 1 2 3`
    - **Effect:** Specifies the layer indices to which the modification should be applied. This enables targeted ablation rather than a blanket change.
  - **`--find-best`**
    - **Usage:** `--find-best`
    - **Effect:** Automatically finds the best refusal direction and applies it, streamlining the workflow.
- **Example:**
  ```bash
  python abliterate.py --model meta-llama/Meta-Llama-3-70B-Instruct apply --find-best --layers 1 2 3
  ```

---

## Summary

The SuperAbliterator CLI offers a versatile and powerful interface for:
- **Caching and Analyzing Activations:** Efficiently capturing model internals.
- **Text Generation:** Generating model responses based on custom prompts.
- **Behavior Testing:** Evaluating how the model reacts to harmful instructions.
- **Directional Modification:** Computing and applying refusal directions to steer model outputs.

For more detailed troubleshooting or help with specific issues, see the [Troubleshooting](Troubleshooting) page.

Explore these commands and parameters to fully harness the capabilities of SuperAbliterator in your research and experiments.
