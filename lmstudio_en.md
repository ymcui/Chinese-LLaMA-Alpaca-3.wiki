## Using LM Studio for Chatting

[LM Studio](https://lmstudio.ai) is a cross-platform (macOS, Windows, Linux) large model chat program capable of loading GGUF format models (from llama.cpp). Below, I'll briefly explain how to use it on macOS as an example. For other uses, please try it yourself and consult the official manual for more information.

### Step 1: Download the Application for Your Platform

Official download link: [LM Studio](https://lmstudio.ai)

<img width="724" alt="image" src="https://github.com/ymcui/Chinese-Mixtral/assets/16095339/43be5862-c01e-42bc-bd05-5d29428add39">

### Step 2: Organize the Model Directory

Create a `models` directory and organize the model files in a format similar to that used by Hugging Face's model repository. You can copy the models or set up symbolic links. For example, the `hfl/llama-3-chinese-instruct-8b` model could be organized in the following directory structure, with the GGUF model (in llama.cpp format) in the last layer:

```
- hfl
  - llama-3-chinese-instruct-8b
    - ggml-model-q8_0.gguf
```

### Step 3: Open the Application and Set the Model Directory

1) After opening the program, click on the last folder icon TAB on the left side.

2) In the Local models folder section, click change and point it to the newly created models directory from Step 2.

3) Once set up, all recognized models will be listed (if none are recognized, try restarting the program).

4) Click on “choose default preset” and select the Llama 3 instruction template.

<img width="1733" alt="image" src="https://github.com/ymcui/Chinese-Mixtral/assets/16095339/eb318cfd-dd08-4d34-8cf2-a1703e85db1b">

### Step 4: Start Chatting

1) Click the third conversation button on the left to enter the chat program.

2) At the top, select a model to load; on the right sidebar, you can set system instructions, enable GPU, context window size, etc.; on the left sidebar, you can start a new conversation.

<img width="1733" alt="image" src="https://github.com/ymcui/Chinese-Mixtral/assets/16095339/bf78014f-1cdb-4363-b8bb-877f5c59eacb">

These steps should help you get started with using LM Studio to run large language models and engage in interactive chat sessions using your model of choice!
