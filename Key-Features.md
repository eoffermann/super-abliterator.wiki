SuperAbliterator offers a robust set of features to help you understand and control transformer model behavior. Here are the key highlights of the toolkit:

## Activation Caching
- **Efficient Data Capture:** Quickly capture model activations from both harmful and harmless instruction datasets.
- **Flexible Dataset Integration:** Supports loading datasets from Hugging Face and custom JSON inputs.
- **Batch Processing:** Designed to efficiently handle large amounts of data using configurable batch sizes.

## Refusal Direction Computation
- **Directional Analysis:** Computes refusal directions in the activation space that help suppress harmful outputs.
- **Dynamic Adjustments:** Allows for both automatic and manual tuning of refusal directions.
- **Score-based Evaluation:** Provides metrics for evaluating the impact of modifications using positive and negative token scores.

## Model Modification
- **Selective Ablation:** Enables targeted modification of specific layers such as MLP outputs and attention weights.
- **Context Management:** Uses context managers to safely experiment with activation modifications.
- **Restoration Capabilities:** Easily revert changes to the original model state after experimentation.

## Command-Line Interface (CLI)
- **Versatile CLI Tool:** The `abliterate.py` script wraps core functionalities, making it simple to cache activations, generate text, test model behavior, and apply modifications.
- **Customizable Parameters:** Supports a wide range of configuration options including model paths, device selection, activation layers, and token sets.
- **Step-by-Step Workflow:** Designed for both quick experimentation and detailed research workflows.

## Gradio Interface (Beta)
- **User-Friendly GUI:** An upcoming graphical interface will simplify model interaction with a point-and-click experience.
- **Interactive Analysis:** Plans include editors for custom instruction lists, real-time activation visualization, and side-by-side output comparisons.
- **Seamless Integration:** The Gradio interface will integrate seamlessly with the CLI, providing an alternative for users who prefer a visual approach.

---

SuperAbliterator’s rich feature set is designed to empower researchers and practitioners to dive deep into model internals, enabling safer and more controlled language model applications.

For more detailed usage instructions, visit the [Quick Start Guide](Quick-Start-Guide) or explore [Advanced Topics](Advanced-Topics).
