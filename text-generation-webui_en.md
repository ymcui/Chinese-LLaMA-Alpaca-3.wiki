## Using text-generation-webui for Inference

[text-generation-webui](https://github.com/oobabooga/text-generation-webui) is a Web UI based on Gradio for running large models, supporting common formats such as Hugging Face and GGUF (llama.cpp).

### Step 1: Install text-generation-webui

text-generation-webui currently supports Windows/Linux/macOS/WSL systems.

1. Download and unzip: [text-generation-webui main.zip](https://github.com/oobabooga/text-generation-webui/archive/refs/heads/main.zip)
2. Run the `start_*.sh` script according to your operating system.
3. Choose your GPU when prompted:

```
What is your GPU?

A) NVIDIA
B) AMD (Linux/MacOS only. Requires ROCm SDK 5.6 on Linux)
C) Apple M Series
D) Intel Arc (IPEX)
N) None (I want to run models in CPU mode)
```

The installation process may take some time. For a more detailed tutorial, please refer to: [webui installation](https://github.com/oobabooga/text-generation-webui?tab=readme-ov-file#how-to-install)

### Step 2: Prepare Model Weights

text-generation-webui currently supports models in **Hugging Face** and **GGUF** formats.

#### Hugging Face Compatible Format

Place the **full version** of Llama-3-Chinese-8B-Instruct in the models folder of text-generation-webui, with the following directory structure:

```
text-generation-webui
└── models
    └── llama-3-chinese-8b-instruct
        ├── config.json
        ├── generation_config.json
        ├── model-00001-of-00004.safetensors
        ├── model-00002-of-00004.safetensors
        ├── model-00003-of-00004.safetensors
        ├── model-00004-of-00004.safetensors
        ├── model.safetensors.index.json
        ├── special_tokens_map.json
        ├── tokenizer_config.json
        └── tokenizer.json
```

#### GGUF Format

For GGUF format, you can place it as a single file directly into the corresponding directory. You can download the relevant weights from [Download GGUF for Full Model](https://github.com/ymcui/Chinese-LLaMA-Alpaca-3?tab=readme-ov-file#下载地址), then rename it. The file directory looks like this:

```
text-generation-webui
└── models
    └── llama-3-chinese-8b-instruct-q4_k.gguf
```

### Step 3: Load Model and Configuration

After installation, run `start_*.sh` again and access the address shown in the browser log to enter the web interface.

```
15:59:59-435616 INFO     Starting Text generation web UI

Running on local URL:  http://127.0.0.1:7860
```

The interface looks like this:

<img width="1733" alt="image" src="https://github.com/ymcui/Chinese-LLaMA-Alpaca-3/assets/16095339/c8c7b7e7-9118-4e58-9c11-fe6a79261ba6">

Next, some configurations need to be done:

1. Select the `model` tab, choose `llama-3-chinese-8b-instruct` from the dropdown list, then click the `load` button to load the model.
2. Select the `parameters` tab, then select the `instruction template` tab, choose `Llama 3` instruction template, and click the `load` button.

### Step 4: Start Chatting

Go back to the `chat` tab, select `Instruct` mode on the right side under `Mode`, and you can start chatting with the model.

For more detailed usage, please explore the web interface yourself or refer to the [official manual](https://github.com/oobabooga/text-generation-webui/wiki). If you encounter installation or runtime issues, please search for solutions or ask questions in the original repository.
