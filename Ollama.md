# Ollama
By default, ShellGPT uses OpenAI's large language models. However, you can also run locally hosted models for free. To do this, you'll need a local LLM backend such as [Ollama](https://github.com/ollama/ollama). Ollama makes it easy to download and run models like [gemma4](https://deepmind.google/models/gemma/gemma-4/).

## Installation
Download and launch Ollama app, for Linux or MacOS:
```shell
curl -fsSL https://ollama.com/install.sh | sh
```
For Windows run:
```shell
irm https://ollama.com/install.ps1 | iex
```

## Setup
You can use any LLM of your choice. In this example, we use `gemma4:e4b`, which requires around **10–12 GB of RAM** and offers solid performance for shell and coding tasks. Note that it is a reasoning model, so it may be slower to generate output depending on your hardware.
Using Ollama pull gemma4:e4b:
```shell
ollama pull gemma4:e4b
```

## ShellGPT configuration
Now when we have Ollama app running we need to configure ShellGPT to use it. To communicate with local LLM backends, ShellGPT utilizes [LiteLLM](https://github.com/BerriAI/litellm). To install it run:
```shell
pip install "shell-gpt[litellm]"
```
Open `~/.config/shell_gpt/.sgptrc` in your text editor, and change following settings:
```text
DEFAULT_MODEL=ollama/gemma4:e4b
OPENAI_USE_FUNCTIONS=false
USE_LITELLM=true
API_BASE_URL=http://localhost:11434
OPENAI_API_KEY=0
```

Check if Ollama backend is running and accessible:
```shell
sgpt "Hello Ollama"
```
