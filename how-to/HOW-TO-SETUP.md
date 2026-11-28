# Setting up llama.cpp with Aider

This guide provides step-by-step instructions for setting up `llama.cpp` and `aider` to work together on your local machine.
This guide is one of the many ways to setup Llama.cpp, this is just the most straightfoward that I know of.

## Prerequisites

- A computer with a reasonably powerful CPU or GPU.
- Git installed.
- Python 3.8 or later.
- pip (Python package manager).


## Step 1: Clone the llama.cpp Repository

First, go to the `llama.cpp` repository from GitHub and go to Releases:

https://github.com/ggml-org/llama.cpp/releases 

## Step 2: Download llama.cpp version that suits your Hardware

[Pre-releases](https://github.com/ggml-org/llama.cpp/releases) 

The following links assume that you are using Windows; Arranged from Slowest to Fastest
[No GPU](https://github.com/ggml-org/llama.cpp/releases/download/b12822/llama-b12822-bin-win-cpu-x64.zip)
[Any GPU](https://github.com/ggml-org/llama.cpp/releases/download/b12822/llama-b12822-bin-win-vulkan-x64.zip)
[Nvidia GPU with CUDA](https://github.com/ggml-org/llama.cpp/releases/download/b12822/llama-b12822-bin-win-cuda-13.5-x64.zip)

## Step 2a: Add Aider to a Project

To integrate `aider` into your project, follow these steps:

1. Install `aider` using pip:
```bash
pip install aider-chat
```

2. Create an `.aider.conf.yml` file in your project directory with the following content:

```yaml
model: "llama.cpp"
model-settings:
  model_path: "/path/to/your/model.gguf"
  # Add other llama.cpp parameters as needed
```

3. Run `aider` in your project directory:
```bash
aider
```
 

## Step 3: Install Aider

[aider](https://aider.chat/) is a command-line AI pair programming tool. Install it using pip:

```bat
pip install aider-chat
```

If you do not have 'pip' installed, run the following commands:
```bat
winget install Python.Python.3.11
```


## Step 4: Configure Aider to Use llama.cpp

Aider can use `llama.cpp` models by specifying the model path and other parameters. 
You will need a pre-trained model file (e.g., in GGUF format). If you do not have one, you can download a model from the Hugging Face Hub.

Create an `.aider.conf.yml` file in your project directory with the following content:

```yaml
model: "llama.cpp"
model-settings:
  model_path: "/path/to/your/model.gguf"
  # Add other llama.cpp parameters as needed
```

## Step 5: Run Aider

Now you can run `aider` in your project directory:

```bash
aider
```

Aider will start an interactive session where you can chat with the LLM and ask it to help with your code.

## Troubleshooting

- Ensure that the model file path is correct and the file exists.
- Check that `llama.cpp` was built successfully and the executable is in the expected location.
- If using GPU acceleration, make sure your CUDA drivers are up to date.

## Additional Resources

- [llama.cpp GitHub Repository](https://github.com/ggerganov/llama.cpp)
- [Aider Documentation](https://aider.chat)
- [Hugging Face Model Hub](https://huggingface.co/models)

## Models I recommend:
- Search models that are 'MoE (Mixture of Experts)' and not 'Dense'
- [unsloth/Qwen3.6-35B-A3B-UD-Q4_K_XL](https://huggingface.co/unsloth/Qwen3.6-35B-A3B-MTP-GGUF)
- [unsloth/gpt-oss-20b-GGUF](https://huggingface.co/unsloth/gpt-oss-20b-GGUF)
- [unsloth/gemma-4-26B-A4B-it-GGUF](https://huggingface.co/unsloth/gemma-4-26B-A4B-it-GGUF)
