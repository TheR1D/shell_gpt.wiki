You can use ShellGPT with [LocalAI](https://github.com/go-skynet/LocalAI), a self-hosted local OpenAI-compatible API. This enables you to utilize ShellGPT without an internet connection, completely free of charge. LocalAI is compatible with various large language models. In this guide, we'll focus on using [GPT4all](https://gpt4all.io/). We'll only be using a CPU to generate completions in this guide, so no GPU is required. However, if you possess an Nvidia GPU or an Apple Silicon M1/M2 chip, LocalAI can potentially utilize the GPU capabilities of your hardware (see LocalAI documentation for more details).

# Model
Firstly, we need to download the model. Usually, it is a large file, approximately 4+ GB.
```shell
mkdir models
wget https://gpt4all.io/models/ggml-gpt4all-j.bin -O models/ggml-gpt4all-j
```

# Server
There are multiple options to run your own [LocalAI](https://github.com/go-skynet/LocalAI) server (read LocalAI documentation for more details). In this example, we will use Docker. Use `-d` option to start the container in detached mode.
```shell
docker run -p 8080:8080 -v $PWD/models:/models -ti --rm quay.io/go-skynet/local-ai:latest --models-path /models --context-size 700 --threads 4
```
Note: The binary inside the image is pre-compiled and may not suit all CPUs. After running the command, you should see something like:
```shell
...
 ┌───────────────────────────────────────────────────┐
 │                   Fiber v2.48.0                   │
 │               http://127.0.0.1:8080               │
 │       (bound on host 0.0.0.0 and port 8080)       │
 │                                                   │
 │ Handlers ............ 31  Processes ........... 1 │
 │ Prefork ....... Disabled  PID ................. 7 │
 └───────────────────────────────────────────────────┘
```
Verify that your model is loaded by LocalAI:
```shell
curl http://localhost:8080/v1/models
# -> {"object":"list","data":[{"id":"ggml-gpt4all-j","object":"model"}]}%
```

# Config
Now that our API server is ready, we need to make a few tweaks in the ShellGPT config file:
```shell
vim ~/.config/shell_gpt/.sgptrc
```
Change the following lines:
```text
OPENAI_API_HOST=http://localhost:8080
DEFAULT_MODEL=ggml-gpt4all-j
```
Since the default prompt of ShellGPT was optimized for OpenAI's GPT models, it's recommended to define a new role for **ggml-gpt4all-j**.
```shell
sgpt --create-role "local_llm"
Enter role description: Provide only shell command without any description.
Enter expecting result, e.g. answer, code, shell command, command description, etc.: shell command
```
And that's it! You should now be able to use ShellGPT with LocalAI.
```shell
sgpt --role local_llm "show all txt files in current folder"
```
Please note that the performance of particular LLMs may vary, and you might not get completions as precise as you would with OpenAI GPT models.