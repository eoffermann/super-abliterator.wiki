**SuperAbliterator** is a comprehensive toolkit designed for performing activation ablation experiments on transformer-based language models. It provides an end-to-end solution for caching activations, computing and applying refusal directions, and modifying model behavior based on both harmful and harmless instruction datasets.

## Background and Motivation

SuperAbliterator began as a series of experiments aimed at understanding and controlling undesirable model behaviors. Over time, it evolved into a robust library that encapsulates core functionalities such as:
- **Activation Caching:** Efficiently capturing internal activations from language models.
- **Refusal Direction Computation:** Identifying directions in activation space that help suppress harmful outputs.
- **Model Modification:** Applying targeted changes to model weights in order to steer responses.

The project builds on the ideas of its predecessor while improving maintainability, ease-of-use, and extensibility.

## Core Components

SuperAbliterator is organized into several key modules:
- **Data Handling:** Loads and processes datasets from Hugging Face, including options for custom JSON inputs for both harmful and harmless instructions.
- **Model Ablation:** Provides tools for monitoring, caching, and modifying transformer activations. This includes methods for both selective ablation (e.g., attention outputs, MLP weights) and comprehensive activation analysis.
- **Command-Line Interface:** A versatile CLI (`abliterate.py`) that wraps the core functionalities, making it simple to perform experiments without writing custom scripts.
- **Gradio Interface (Beta):** An upcoming graphical interface designed to further simplify experimentation by providing a user-friendly, interactive experience.

## Design Philosophy

SuperAbliterator is built around a few key principles:
- **Modularity:** Each component is designed to be easily interchangeable and extensible. Whether you're adjusting activation caching methods or tweaking refusal direction calculations, the toolkit's modular design allows for customization.
- **Ease of Use:** With clear documentation and a straightforward CLI, SuperAbliterator is accessible to both researchers and practitioners.
- **Robustness:** The toolkit supports a wide range of models and datasets, ensuring reliable performance across diverse experimental setups.

## Getting Started

To dive into the project:
- Visit [Installation and Setup](Installation-and-Setup) to set up your environment.
- Check out the [Quick Start Guide](Quick-Start-Guide) for a step-by-step walkthrough of basic operations.
- For detailed usage examples and advanced techniques, explore the [Advanced Topics](Advanced-Topics) section.

SuperAbliterator empowers you to experiment with and understand the internal mechanics of language models, ultimately leading to safer and more controlled AI systems.

---

For more information on the project’s features and roadmap, see [Key Features](Key-Features) and [Future Directions](Future-Directions).