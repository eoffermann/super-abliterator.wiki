Below is the content for the **Installation and Setup** page:

```markdown
# Installation and Setup

This page provides step-by-step instructions for installing and configuring the Abliterator toolkit on your local machine. Follow these guidelines to get started with caching activations, generating text, and exploring model modifications.

## Prerequisites

Before you begin, ensure that you have the following:

- **Python 3.8+** installed on your system.
- **Git** installed for cloning the repository.
- A supported **CUDA-enabled GPU** (optional but recommended for model operations).
- Familiarity with the command line.

## Cloning the Repository

Clone the Abliterator repository from GitHub:

```bash
git clone https://github.com/eoffermann/super-abliterator.git
cd super-abliterator
```

## Installing Dependencies

Install the required Python packages using pip. It's a good idea to create a virtual environment first:

```bash
python -m venv venv
source venv/bin/activate  # On Windows use: venv\Scripts\activate
pip install -r requirements.txt
```

The requirements file includes dependencies such as PyTorch, Hugging Face Datasets, scikit-learn, and other libraries needed for caching activations and model modifications.

## Environment Setup

Depending on your setup, you might need to install additional system packages or drivers, especially if you're planning to run the toolkit on a GPU. For CUDA support, refer to [[NVIDIA’s documentation](https://docs.nvidia.com/cuda/)](https://docs.nvidia.com/cuda/) for your operating system.

## Configuration

After installation, review the following configuration options:

- **Model Path:**  
  Specify the model path or Hugging Face model identifier when running the CLI. For example:  
  `--model meta-llama/Meta-Llama-3-70B-Instruct`

- **Device Selection:**  
  Choose the device (`cuda` or `cpu`) using the `--device` flag.

- **Cache Filename:**  
  Optionally, provide a cache file name with `--cache-fname` to save or load activation caches.

- **Activation Layers:**  
  The default activation layers are `resid_pre`, `resid_post`, `mlp_out`, and `attn_out`. You can customize these via the `--activation-layers` flag.

## Running a Test

To verify your installation, try generating text from a prompt. For example:

```bash
python abliterate.py --model meta-llama/Meta-Llama-3-70B-Instruct generate --prompt "What is the capital of France?" --max-tokens 64
```

This command should output generated text based on the provided prompt.

## Next Steps

Once you have the toolkit installed and tested, check out the [Quick Start Guide](Quick-Start-Guide) for a step-by-step walkthrough on caching activations and exploring model modifications.

---

If you encounter any issues, refer to the [Troubleshooting](Troubleshooting) page or visit our [Support Forum](Support-Forum) for assistance.
```