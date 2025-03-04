The Gradio Interface for SuperAbliterator is currently in beta. This graphical interface is designed to simplify and enhance your workflow by providing an interactive, point-and-click experience for model activation ablation experiments. Although still under development, the interface promises a rich set of features to manage custom instructions, visualize activations, and compare model outputs.

---

## 1. Custom Instruction Lists Editor

In this section, users can view, edit, and upload custom harmful and harmless instruction lists. The interface supports importing and exporting JSON files for easy sharing and persistence.

**Placeholder Screenshot:**

![Custom Instruction Lists Editor](docs/images/dummy.png)

---

## 2. Activation Layers Selection

This panel provides checkboxes for selecting which activation layers you want to monitor and modify. It lets you choose from the default options (e.g., `resid_pre`, `resid_post`, `mlp_out`, `attn_out`) or add your own custom layers for detailed analysis.

**Placeholder Screenshot:**

![Activation Layers Selection](docs/images/dummy.png)

---

## 3. Generate Text with Abliteration Comparison

Here, you can input a prompt to generate text responses from the model. The interface displays the original output alongside the output after applying abliteration modifications, so you can easily compare the effects of your interventions.

**Placeholder Screenshot:**

![Generate Text with Abliteration Comparison](docs/images/dummy.png)

---

## 4. Batch Analysis Panel

This section is dedicated to running batch experiments on harmful datasets. It displays generated outputs along with key analysis metrics, such as positive and negative token scores, allowing you to evaluate the overall performance and behavior of your modifications.

**Placeholder Screenshot:**

![Batch Analysis Panel](docs/images/dummy.png)

---

## 5. Abliteration Process & Export Panel

The Abliteration Process panel guides you through:
- **Model Selection:** Choose your desired model either via default configurations or by searching for new models on Hugging Face.
- **Device and Cache Management:** Select the computing device (CPU/CUDA) and load a cached activation file from a dropdown.
- **Running Ablation:** Initiate the ablation process with clear progress logging, showing the effects of the best refusal direction.
- **Export Options:** Save the modified model state and explore simulated quant generation for various configurations.

**Placeholder Screenshot:**

![Abliteration Process & Export Panel](docs/images/dummy.png)

---

## Next Steps

As the Gradio Interface is under active development, future updates will include:
- Enhanced visualization tools for real-time activation monitoring.
- More detailed controls for adjusting refusal directions.
- Additional customization options for batch experiments and export formats.

For any issues or feedback, please refer to the [Troubleshooting](Troubleshooting) page or join our [Support Forum](Support-Forum).
