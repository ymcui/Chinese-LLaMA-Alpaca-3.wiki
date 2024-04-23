## Using Ollama for Chatting

[Ollama](https://ollama.com) is a multi-platform (macOS, Windows, Linux) large model chat program capable of loading models in GGUF format (`llama.cpp`). The following is a brief introduction on how to use it. For other purposes, please try it out yourself and refer to the official manual for more information.

### Step 1: Download the Application for Your Platform

Go to the official page to download the software for your platform: https://ollama.com/download

<img width="456" alt="image" src="https://github.com/ymcui/Chinese-LLaMA-Alpaca-3/assets/16095339/6430ae79-88a4-4118-9589-6c7cecf8045f">

### Step 2: Install Ollama

- macOS: After downloading, directly drag it into "Applications"
- Windows preview: Download and run the exe file
- Linux: Execute the following command

```
curl -fsSL https://ollama.com/install.sh | sh
```

For other platforms, please refer to: https://github.com/ollama/ollama?tab=readme-ov-file#ollama

### Step 3: Create a `Modelfile`

Write a `Modelfile` in a text editor with the following content:

```
FROM /your-path-to-ggml/ggml-model-q8_0.gguf
TEMPLATE """{{ if .System }}system

{{ .System }}{{ end }}{{ if .Prompt }}user

{{ .Prompt }}{{ end }}assistant

{{ .Response }}"""
SYSTEM """"""
PARAMETER num_keep 24
PARAMETER stop 
PARAMETER stop 
PARAMETER stop 
PARAMETER stop assistant
```

Where:

- `FROM` points to the path of the GGUF file, here used is the Instruct model for chat interaction
- `TEMPLATE` defines the instruction template format for Llama-3-Instruct
- `SYSTEM` sets system commands (currently set to none)
- `PARAMETER` fields define some hyperparameters, see the detailed list here: https://github.com/ollama/ollama/blob/main/docs/modelfile.md

### Step 4: Create a Model Instance

Run the following command in the terminal to create a model instance named llama3-zh-inst, loading the `Modelfile` configuration:

```bash
ollama create llama3-zh-inst -f Modelfile
```

Log output during the creation process like:

```
transferring model data
creating model layer
creating template layer
creating system layer
creating parameters layer
creating config layer
using already created layer sha256:f2a44c6358e8e0a60337f8a1b31f55f457558eeefd4f344272e44b0e73a86a32
using already created layer sha256:8ab4849b038cf0abc5b1c9b8ee1443dca6b93a045c2272180d985126eb40bf6f
writing layer sha256:b821abf159071cfc90f0941b5ca7ef721f229cfcfadcf95b5c58d0ceb3e773c7
writing layer sha256:dc4ec177268acc3382fc6c3a395e577bf13e9e0340dd313a75f62df95c48bc1d
writing manifest
success
```

After the output says `success`, it indicates the creation is complete.

### Step 5: Start Chatting

Enter the following command to start the chat program

```bash
ollama run llama3-zh-inst
```

After `>>>`, enter user commands; type `/bye` to end the chat.

For other uses of ollama, please refer to the official documentation: https://github.com/ollama/ollama?tab=readme-ov-file#cli-reference
