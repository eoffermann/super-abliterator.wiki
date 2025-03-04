This page provides a thorough walkthrough for debugging installation issues and common problems that may arise when setting up or running SuperAbliterator. It also explains how to seek help and report issues through GitHub Discussions and Issues.

---

## 1. Debugging Your Installation

SuperAbliterator relies on several key libraries, including PyTorch, Hugging Face Datasets, scikit-learn, and more. Here are steps and tips to diagnose and resolve common installation problems:

### a. Verify Your Python Environment
- **Python Version:**  
  Ensure you are running Python 3.8 or higher. You can check your Python version by running:
  ```bash
  python --version
  ```
- **Virtual Environment:**  
  It is recommended to use a virtual environment to avoid conflicts:
  ```bash
  python -m venv venv
  source venv/bin/activate  # Windows: venv\Scripts\activate
  ```

### b. Installing Dependencies
- **Using pip:**  
  Run the following command to install dependencies:
  ```bash
  pip install -r requirements.txt
  ```
  If errors occur during this step, check the error message for missing packages or compatibility issues.

- **Using Conda:**  
  If you prefer conda, export your environment after installing:
  ```bash
  conda env export > environment.yml
  ```
  Then, share this file when seeking assistance.

### c. Common Library Issues
- **PyTorch:**  
  Ensure that the version of PyTorch you install is compatible with your CUDA version (if using GPU). Visit the [[PyTorch Get Started](https://pytorch.org/get-started/locally/)](https://pytorch.org/get-started/locally/) page to select the correct command.
- **Hugging Face Datasets:**  
  If you encounter issues loading datasets, check your internet connection, or try updating the library:
  ```bash
  pip install --upgrade datasets
  ```
- **scikit-learn & Others:**  
  Conflicts may occur with older versions of libraries. Running `pip freeze` (or `conda env export`) will help diagnose version mismatches.

### d. Memory and Performance Issues
- **GPU Memory:**  
  If you run into CUDA out-of-memory errors, try reducing the `--batch-size` or switching to CPU mode using `--device cpu`.
- **Garbage Collection:**  
  Use the utility functions (like `clear_mem`) provided in the toolkit to free GPU memory after heavy operations.

---

## 2. How to Ask for Help

### a. GitHub Discussions
- **Purpose:**  
  Use Discussions for feature requests, general help, and how-to questions.
- **Guidelines:**  
  - Clearly describe the problem you are facing.
  - Include steps to reproduce the issue.
  - Share your system configuration and environment details.

### b. GitHub Issues
- **Purpose:**  
  **Only** use Issues for reporting bugs or actual problems in the code. Do **not** use Issues for feature requests or general help.
- **Guidelines:**  
  - Ensure that your issue is not a duplicate by searching existing Issues.
  - Provide a minimal reproducible example if possible.
  - Include detailed error messages and stack traces.

---

## 3. Template for Reporting Problems

When documenting a problem, please include the following details in your report (whether on Discussions for help or Issues for bug reports):

### **Subject:**  
A concise title summarizing the problem.

### **Description:**
- **Summary:**  
  A brief description of the issue.
- **Expected Behavior:**  
  What you expected to happen.
- **Actual Behavior:**  
  What actually happened.

### **System Configuration:**
- **Operating System:** (e.g., Windows 10, Ubuntu 20.04)
- **Python Version:** (e.g., Python 3.9.7)
- **Hardware:** (e.g., GPU model, CPU type)
- **Environment Setup:**  
  If using Conda, attach your environment export:
  ```bash
  conda env export > environment.yml
  ```
  Alternatively, use `pip freeze` to list installed packages:
  ```bash
  pip freeze
  ```

### **Steps to Reproduce:**
1. Provide a step-by-step guide to reproduce the error.
2. Include any commands you ran and their outputs.
3. Share relevant configuration or command-line parameters.

### **Stack Trace/Logs:**
- Include the full stack trace and any error messages you received.
- If the output is long, use markdown code blocks to format it:
  ```bash
  <insert stack trace or log here>
  ```

### **Additional Context:**
- Mention if you have tried any troubleshooting steps.
- Link to any relevant documentation or previous issues.

### **Example Report:**
```markdown
**Subject:** CUDA Out-of-Memory Error During Activation Caching

**Description:**
- **Summary:** When attempting to cache activations using `python abliterate.py ... cache`, I encountered a CUDA out-of-memory error.
- **Expected Behavior:** The caching process should complete without exhausting GPU memory.
- **Actual Behavior:** The process fails with a CUDA out-of-memory error after processing 128 samples.

**System Configuration:**
- **Operating System:** Ubuntu 20.04
- **Python Version:** Python 3.9.7
- **Hardware:** NVIDIA RTX 3080
- **Environment Setup:** Attached below is my `conda env export`:
  ```yaml
  <contents of environment.yml>
  ```

**Steps to Reproduce:**
1. Activate virtual environment:
   ```bash
   source venv/bin/activate
   ```
2. Run the caching command:
   ```bash
   python abliterate.py --model meta-llama/Meta-Llama-3-70B-Instruct cache --N 512 --batch-size 8
   ```
3. The error appears after processing approximately 128 samples.

**Stack Trace/Logs:**
```bash
Traceback (most recent call last):
  File "abliterate.py", line 123, in <module>
    model_instance.cache_activations(N=512, batch_size=8)
  File "...", line 456, in cache_activations
    torch.cuda.OutOfMemoryError: CUDA out of memory. Tried to allocate ...
```

**Additional Context:**
I have verified that my GPU has sufficient memory for other tasks. Reducing the batch size did not completely resolve the issue.
```

---

## Summary

By following the steps above, you can diagnose common installation issues with SuperAbliterator and provide detailed reports when seeking help. Remember:
- Use **Discussions** for feature requests and help.
- Use **Issues** strictly for reporting bugs.
- Provide as much detail as possible, including environment details, reproduction steps, and error logs.

For any additional guidance, please refer to this page and consult our [Quick Start Guide](Quick-Start-Guide) or [Installation and Setup](Installation-and-Setup) sections.
