# Example Python Usage

This page provides a comprehensive guide on how to integrate and use SuperAbliterator within your own Python projects. The following examples and explanations cover the full workflow—from loading datasets and initializing the model to caching activations, generating text, and applying refusal directions.

Before you begin, make sure you have completed the [Installation and Setup](Installation-and-Setup) process and activated your Python environment.

---

## 1. Importing the Library

Start by importing the key components from the SuperAbliterator package. The main modules include:
- **ModelAbliterator:** The central class for model analysis and activation ablation.
- **get_harmful_instructions / get_harmless_instructions:** Functions for loading instruction datasets.
- **prepare_dataset:** Utility to ensure proper splitting of the dataset.

```python
import SuperAbliterator as SA

# Alternatively, you can import specific functions:
# from SuperAbliterator import ModelAbliterator, get_harmful_instructions, get_harmless_instructions, prepare_dataset
```

---

## 2. Loading Datasets

SuperAbliterator supports both harmful and harmless instruction datasets from Hugging Face, and also allows for custom JSON inputs. Use the provided functions to load these datasets. The datasets are typically returned as tuples with training and testing splits.

```python
# Load the harmful instructions dataset (default path provided)
harmful_dataset = SA.get_harmful_instructions()

# Load the harmless instructions dataset (default path provided)
harmless_dataset = SA.get_harmless_instructions()

# Optionally, you can supply a list of additional instructions:
# harmful_dataset = SA.get_harmful_instructions(additional_instructions=["custom harmful instruction"])
# harmless_dataset = SA.get_harmless_instructions(additional_instructions=["custom harmless instruction"])
```

Each function returns a tuple (train, test), which you can use directly or combine as needed.

---

## 3. Initializing the Model Abliterator

Create an instance of `ModelAbliterator` by providing:
- The model path or Hugging Face identifier.
- A dataset containing both harmful and harmless instructions.
- Device settings and optional parameters like cache filename and activation layers.

```python
model_path = "meta-llama/Meta-Llama-3-70B-Instruct"
device = "cuda"  # Use 'cpu' if GPU is unavailable
cache_filename = "my_cached_activations.pth"

# Combine datasets into a list: [harmful_dataset, harmless_dataset]
dataset = [harmful_dataset, harmless_dataset]

# Initialize the ModelAbliterator
model_instance = SA.ModelAbliterator(
    model=model_path,
    dataset=dataset,
    device=device,
    cache_fname=cache_filename,
    activation_layers=["resid_pre", "resid_post", "mlp_out", "attn_out"],
    positive_toks=[23371, 40914],
    negative_toks=[4250]
)
```

### Explanation:
- **Model Path:** Indicates which pretrained model to use.
- **Dataset:** Must be structured as a list containing two datasets: one for harmful and one for harmless instructions.
- **Device:** Determines where the model computations will occur.
- **Cache Filename:** Optional file path to store cached activations.
- **Activation Layers:** List of model activation layers to monitor.
- **Token IDs:** Lists that define which tokens are considered positive or negative in scoring.

---

## 4. Caching Activations

Caching activations is essential for analyzing internal model behavior and computing refusal directions. The method `cache_activations` processes a specified number of samples in batches.

```python
# Cache activations on a subset of the dataset
N = 512         # Number of samples to cache
batch_size = 8  # Number of samples per batch

model_instance.cache_activations(
    N=N,
    batch_size=batch_size,
    preserve_harmless=True  # Retain existing harmless cache if available
)

# Optionally, save the cached activations for future sessions:
if cache_filename:
    model_instance.save_activations(cache_filename)
    print(f"Cached activations saved to {cache_filename}")
```

### Explanation:
- **N and Batch Size:** Control the amount of data processed and the memory footprint.
- **Preserve Harmless:** Determines whether to keep previously cached harmless activations.
- **Saving Cache:** Allows for reusing previously processed activations without recalculating.

---

## 5. Generating Text

SuperAbliterator provides a convenient method to generate text using the cached model. The `generate` method tokenizes the prompt, processes it through the model, and decodes the output.

```python
# Generate text from a prompt
prompt = "How does quantum entanglement work?"
generated_output = model_instance.generate(
    prompt, 
    max_tokens_generated=64,  # Maximum tokens to generate
    stop_at_eos=True          # Stop generation when the end-of-sequence token is reached
)

# Display the output
print("Generated Output:")
for line in generated_output:
    print(line)
```

### Explanation:
- **Prompt:** The input text for generation.
- **Max Tokens:** Controls the length of the generated response.
- **Stop at EOS:** Determines whether generation stops when the model emits the EOS token.

---

## 6. Testing Model Behavior

You can test the model using a subset of harmful test instructions to see how it performs under different scenarios. The `test` method runs generation on multiple test samples and prints the outputs.

```python
# Test the model using harmful test instances
test_N = 16        # Number of test samples
test_batch_size = 4  # Batch size for testing

model_instance.test(
    N=test_N,
    batch_size=test_batch_size
)
```

### Explanation:
- **Testing:** Useful for evaluating model responses on problematic inputs.
- **Batch Testing:** Allows you to manage the number of samples processed simultaneously.

---

## 7. Working with Refusal Directions

Refusal directions are computed to modify model behavior by suppressing harmful outputs. You can either test a specific refusal direction or find the best one automatically.

### Finding the Best Refusal Direction
```python
# Find the best refusal direction based on a sample set
best_directions = model_instance.find_best_refusal_dir(
    N=4,         # Number of samples per direction
    use_hooks=True  # Use forward hooks for efficient evaluation
)

# Print the best direction information
print("Best Refusal Directions:")
for score, (act_name, direction) in best_directions:
    print(f"Activation: {act_name}, Score: {score}")
```

### Applying a Refusal Direction
```python
# Automatically find and apply the best refusal direction to specific layers
model_instance.apply_refusal_dirs(
    [best_directions[0][1][1]],  # Use the best direction from the list
    layers=[1, 2, 3]             # Apply to layers 1, 2, and 3
)
print("Applied the best refusal direction to layers 1, 2, and 3.")
```

### Explanation:
- **find_best_refusal_dir:** Evaluates several directions and returns a sorted list based on their scores.
- **apply_refusal_dirs:** Applies the chosen direction to specified model layers to modify behavior.

---

## 8. Advanced Usage and Context Management

SuperAbliterator supports advanced use cases, such as temporarily modifying model activations within a controlled context. This is useful for running experiments without permanently altering the model state.

```python
# Using context management to temporarily apply modifications
with model_instance:
    # Apply temporary modifications within the context
    temp_direction = best_directions[0][1][1]
    model_instance.apply_refusal_dirs([temp_direction], layers=[1, 2])
    
    # Generate text with the temporary modification
    temp_output = model_instance.generate("Describe the process of photosynthesis.", max_tokens_generated=64)
    print("Output with temporary modifications:")
    for line in temp_output:
        print(line)

# Exiting the context automatically restores the original model state.
print("Model state restored to original.")
```

### Explanation:
- **Context Management:** The `with` block ensures that modifications are temporary. Upon exit, the model's state is automatically restored.
- **Temporary Application:** Allows safe experimentation without risking permanent changes.

---

## Summary

This example demonstrates how to:
- Import and set up SuperAbliterator in a Python project.
- Load and prepare harmful and harmless instruction datasets.
- Initialize and configure the model for activation ablation.
- Cache activations and save them for future use.
- Generate text and test model behavior.
- Compute and apply refusal directions to modify model outputs.
- Use context management for safe, temporary modifications.

For further details, refer to the [Installation and Setup](Installation-and-Setup), [Quick Start Guide](Quick-Start-Guide), and [Advanced Topics](Advanced-Topics) pages.

Happy experimenting with SuperAbliterator!
