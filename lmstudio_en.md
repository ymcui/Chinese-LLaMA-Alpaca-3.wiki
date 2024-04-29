## Using LM Studio for Chatting

[LM Studio](https://lmstudio.ai) is a cross-platform (macOS, Windows, Linux) large model chat program capable of loading GGUF format models (from llama.cpp). Below, I'll briefly explain how to use it on macOS as an example. For other uses, please try it yourself and consult the official manual for more information.

### Step 1: Download the Application for Your Platform

Official download link: [LM Studio](https://lmstudio.ai)

<img width="800" alt="image" src="https://github.com/ymcui/Chinese-LLaMA-Alpaca-3/assets/16095339/408bb076-49cf-4e16-b691-30a15ac1b6c2">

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

![step3](https://github.com/ymcui/Chinese-LLaMA-Alpaca-3/assets/16095339/c785c192-7c82-4101-a7f6-00b773834856)

### Step 4: Start Chatting

1) Click the third conversation button on the left to enter the chat program.

2) At the top, select a model to load; on the right sidebar, you can set system instructions, enable GPU, context window size, etc.; on the left sidebar, you can start a new conversation.

![step4](https://github.com/ymcui/Chinese-LLaMA-Alpaca-3/assets/16095339/22f273c2-c70b-431d-a281-9c9490e0f217)

These steps should help you get started with using LM Studio to run large language models and engage in interactive chat sessions using your model of choice!
