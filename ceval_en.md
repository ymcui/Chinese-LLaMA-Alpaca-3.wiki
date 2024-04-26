## C-Eval Inference Script

This project tests the related model effects on the [C-Eval Evaluation Dataset](https://cevalbenchmark.com), which includes 12.3K multiple-choice questions covering 52 subjects. The following will introduce the prediction method for the C-Eval dataset.

### Data Preparation

Download the evaluation dataset from the [C-Eval official](https://github.com/SJTU-LIT/ceval "Markdown") specified path and unzip it to the `data` folder:

```
wget https://huggingface.co/datasets/ceval/ceval-exam/resolve/main/ceval-exam.zip
unzip ceval-exam.zip -d data
```

Place the `data` folder under the `scripts/ceval` directory of this project.

### Run the Prediction Script

Execute the following script:

```bash
model_path=path/to/llama-3-chinese
output_path=path/to/your_output_dir

cd scripts/ceval
python eval.py \
    --model_path ${model_path} \
    --cot False \
    --few_shot False \
    --with_prompt False\
    --constrained_decoding True \
    --temperature 0.2 \
    --n_times 1 \
    --ntrain 5 \
    --do_save_csv False \
    --do_test False \
    --output_dir ${output_path} \
```

#### Parameter Explanation

* `model_path`: Directory where the evaluation model is located (complete Llama-3-Chinese or Llama-3-Chinese-Instruct model, not LoRA)
* `cot`: Whether to use chain-of-thought
* `few_shot`: Whether to use few-shot
* `ntrain`: When `few_shot=True`, specify the number of few-shot instances (5-shot: `ntrain=5`); not applicable when `few_shot=False`
* `with_prompt`: Whether the model input includes instructions specifically for the Llama-3-Instruct model
* `constrained_decoding`: Since the standard answer format for the C-Eval evaluation is options 'A'/'B'/'C'/'D', we offer two schemes for extracting answers from the model-generated content:
  * When `constrained_decoding=True`, calculate the probability of the model's first token being 'A', 'B', 'C', 'D' and choose the highest probability as the answer
  * When `constrained_decoding=False`, use regular expressions to extract the answer from the model-generated content
* `temperature`: The temperature during model decoding
* `n_times`: Specify the number of repetitions for evaluation, which will create folders under `output_dir` for the specified number of times
* `do_save_csv`: Whether to save the model-generated results and extracted answers in a CSV file
* `output_dir`: Specify the output path for the evaluation results
* `do_test`: Test on the valid or test set: When `do_test=False`, test on the valid set; when `do_test=True`, test on the test set
* `load_in_4bit`: Load the model in 4bit quantization
* `use_flash_attention_2`: Use flash-attn2 for accelerated inference, otherwise use SDPA for acceleration.

### Evaluation Output

- After the model prediction is complete, directories `outputs/take*` are generated, where `*` represents a number, ranging from 0 to `n_times-1`, storing the results of `n_times` decoding.

- `outputs/take*` contains two JSON files, `submission.json` and `summary.json`. If `do_save_csv=True`, it will also include 52 CSV files containing saved model-generated results and extracted answers.

* `submission.json` is a file storing the model evaluation answers generated according to the official submission specifications, formatted as:

  ```
  {
      "computer_network": {
          "0": "A",
          "1": "B",
          ...
      },
      "marxism": {
          "0": "B",
          "1": "A",
          ...
      },
      ...
  }
  ```

* `summary.json` includes the model's evaluation results under 52 topics, 4 major categories, and the overall average. For example, the `All` field in the JSON file will show the overall average performance:

  ```json
  "All": {
    "score": 0.35958395,
    "num": 1346,
    "correct": 484.0
  }
  ```

  where `score` is the accuracy, `num` is the total number of test samples, and `correct` is the number of correct answers.

⚠️ **Note, when predicting on the test set (`do_test=True`), because there are no test set labels, `score` and `correct` will be 0, which is normal.** Test set results require submitting the `submission.json

` file to the official C-Eval for retrieval, please refer to the official C-Eval submission process for details.
