## 使用text-generation-webui进行推理

### GGUF版仍然需要等待该软件对llama.cpp的最新改动适配，否则会出现无限生成的问题

[text-generation-webui](https://github.com/oobabooga/text-generation-webui)是一种基于Gradio的用于运行大模型的Web UI，支持Hugging Face，GGUF（llama.cpp）等常见格式。

### Step 1: 安装text-generation-webui
text-generation-webui目前支持Windows/Linux/macOS/WSL系统。

1、下载并解压：https://github.com/oobabooga/text-generation-webui/archive/refs/heads/main.zip

2、根据不同操作系统，执行`start_*.sh`脚本

3、根据提示选择GPU

```
What is your GPU?

A) NVIDIA
B) AMD (Linux/MacOS only. Requires ROCm SDK 5.6 on Linux)
C) Apple M Series
D) Intel Arc (IPEX)
N) None (I want to run models in CPU mode)
```

安装过程较长，请耐心等待。更详细的教程请参考：[webui installation](https://github.com/oobabooga/text-generation-webui?tab=readme-ov-file#how-to-install)

### Step 2: 准备模型权重
text-generation-webui目前支持**Hugging Face**、**GGUF**等格式的模型。
#### Hugging Face兼容格式

将**完整版**Llama-3-Chinese-8B-Instruct放到text-generation-webui的models文件夹下，目录文件如下所示：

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
#### GGUF格式
如果是GGUF格式，可作为一个单独文件直接放到对应目录中。相应权重可从[完整模型下载 GGUF](https://github.com/ymcui/Chinese-LLaMA-Alpaca-3?tab=readme-ov-file#下载地址)下载，然后重命名，文件目录如下：
```
text-generation-webui
└── models
    └── llama-3-chinese-8b-instruct-q4_k.gguf
```
### Step 3: 加载模型和配置

安装完毕之后，再次运行`start_*.sh`，浏览器中访问日志显示的地址，即可进入网页界面。

```
15:59:59-435616 INFO     Starting Text generation web UI

Running on local URL:  http://127.0.0.1:7860
```

界面如下所示：

<img width="1733" alt="image" src="https://github.com/ymcui/Chinese-LLaMA-Alpaca-3/assets/16095339/c8c7b7e7-9118-4e58-9c11-fe6a79261ba6">

接下来要进行一些配置：

1）选择`model`选项卡，在下拉列表里选择`llama-3-chinese-8b-instruct`，再点击`load`按钮，即可加载模型。

2）选择`parameters`选项卡，再选择`instruction tempalte`选项卡，指令模板形如：

```
{% set loop_messages = messages %}{% for message in loop_messages %}{% set content = '<|start_header_id|>' + message['role'] + '<|end_header_id|>

'+ message['content'] | trim + '<|eot_id|>' %}{% if loop.index0 == 0 %}{% set content = '<|begin_of_text|>' + content %}{% endif %}{{ content }}{% endfor %}{{ '<|start_header_id|>assistant<|end_header_id|>

' }}
```

### Step 4：开始聊天

回到`chat`选项卡，右侧的`Mode`选择`Instruct`，即可开始与模型对话。

更详细的用法请自行探索网页界面，或参考[官方手册](https://github.com/oobabooga/text-generation-webui/wiki)。如果遇到安装或者运行问题还请到原repo下搜索解决方案或提问。
