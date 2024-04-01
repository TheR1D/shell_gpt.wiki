ShellGPT utilizes [LiteLLM](https://github.com/BerriAI/litellm) in order to communicate with various LLM backends. To install it run:
```shell
pip install shell-gpt[litellm]
```

Make sure to enforce LiteLLM usage in your config file `~/.config/shell_gpt/.sgptrc` and set API key:
```text
USE_LITELLM=true
OPENAI_API_KEY=your_azure_key
```

After we installed LiteLLM and set it in config file, we need to add few ENV variables:
```shell
export AZURE_API_BASE=YOUR_API_BASE
export AZURE_API_VERSION=YOUR_API_VERSION
export AZURE_AD_TOKEN=YOUR_TOKEN # Optional
export AZURE_API_TYPE=YOUR_API_TYPE # Optional
```

And that's it, now you can run ShellGPT with Azure backend.
```shell
sgpt --model azure/<your_deployment_name> --no-functions "Hi Azure"
```