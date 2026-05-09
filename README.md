# Prompt Engineering for LLMs

A project focused on applying prompt engineering techniques with Large Language Models (LLMs) using the Mistral API and a Kaggle dataset.

This project demonstrates how structured prompts, reasoning-based prompting, and automated evaluation metrics can improve generated responses from language models.

---

## Project Overview

This project:

- Downloads a prompt engineering dataset from Kaggle
- Uses the Mistral Large Language Model API
- Generates responses using structured step-by-step prompts
- Evaluates generated responses using:
  - BERTScore
  - GPT-based scoring
- Saves outputs and evaluation results for further analysis

The workflow showcases practical prompt engineering and automated response evaluation pipelines for LLM applications.

---

## Features

- Kaggle dataset integration
- Prompt generation using chain-of-thought prompting
- Response generation with Mistral AI
- Automated evaluation with BERTScore
- GPT-style scoring with caching
- CSV export of evaluation results
- Pickle-based response storage

---

## Technologies Used

- Python
- Pandas
- KaggleHub
- Mistral AI API
- BERTScore
- Transformers
- PyTorch
- Tabulate

---

## Dataset

Dataset Used:

`sarfaraz021/prompt-engineering-dataset`

Dataset includes:

- Prompt
- Prompt Type
- Prompt Length
- Response

---

## Project Structure

```bash
Prompt-Engineering-for-LLMs/
│
├── main.py
├── final_results.csv
├── mistral_output.pkl
├── gpt_scores_cache.json
├── README.md
└── requirements.txt
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/prompt-engineering-for-llms.git

cd prompt-engineering-for-llms
```

Install dependencies:

```bash
pip install kagglehub pandas mistralai bert-score tabulate
```

---

## Configuration

Add your Mistral API key inside the script:

```python
API_KEY = "your_api_key_here"
```

---

## How It Works

### 1. Dataset Download

The dataset is downloaded directly using KaggleHub.

```python
dataset_path = dataset_download(DATASET_REF)
```

---

### 2. Prompt Engineering

The project generates structured prompts using chain-of-thought reasoning.

Example:

```python
def generate_prompt(question):
    return (
        f"Let's think step by step:\n"
        f"1. {question}\n"
        f"2. Provide a detailed breakdown of the reasoning.\n"
        f"3. Conclude with the best possible answer."
    )
```

---

### 3. Response Generation

Responses are generated using the Mistral Large model.

```python
response = client.chat.complete(
    model=MODEL,
    messages=[{"role": "user", "content": prompt}],
)
```

---

### 4. Evaluation Metrics

#### BERTScore

Measures semantic similarity between generated and reference answers.

```python
P, R, F1 = score(
    generated_answers,
    reference_answers,
    lang="en",
    rescale_with_baseline=True
)
```

#### GPTScore

Uses an LLM to evaluate generated responses based on:

- Relevance
- Coherence
- Completeness

---

## Output Files

### final_results.csv

Contains:

- Question
- Generated Answer
- BERT F1 Score
- GPTScore

### mistral_output.pkl

Stores serialized generated responses.

### gpt_scores_cache.json

Caches evaluation scores to reduce repeated API calls.

---

## Sample Workflow

```bash
📦 Downloading dataset from KaggleHub...

📊 Loading dataset...

🤖 Generating responses...

📏 Calculating BERTScore...

🧠 Calculating GPTScore...

💾 Results saved to 'final_results.csv'
```

---

## Example Use Cases

- Prompt engineering experimentation
- LLM response evaluation
- AI research projects
- NLP benchmarking
- Educational demonstrations for generative AI

---

## System Architecture

The system follows a simple pipeline-based architecture for prompt generation, response generation, and evaluation.

```text
Kaggle Dataset
     |
     v
Load Dataset with Pandas
     |
     v
Analyze Dataset
     |
     v
Generate Structured Prompts
     |
     v
Mistral Large LLM API
     |
     v
Generated Responses
     |
     v
Evaluation Layer
 ┌───────────────┬───────────────┐
 |               |               |
 v               v
BERTScore       GPTScore
 |               |
 v               v
Final Scores and Evaluation Results
     |
     v
Save Outputs
 ┌──────────────────────┬──────────────────────┬──────────────────────┐
 |                      |                      |
 v                      v                      v
final_results.csv   mistral_output.pkl   gpt_scores_cache.json
```

### Architecture Flow

1. The Kaggle dataset is downloaded using KaggleHub.

2. The dataset is loaded and analyzed using Pandas.

3. Each input prompt is converted into a structured prompt using step-by-step reasoning.

4. The structured prompt is sent to the Mistral Large model through the Mistral API.

5. The generated response is evaluated using BERTScore and GPTScore.

6. Final results are saved into CSV, Pickle, and JSON files for future analysis.

## Future Improvements

- Add support for multiple LLM providers
- Integrate BLEU and ROUGE metrics
- Build a web-based evaluation dashboard
- Add prompt optimization techniques
- Support larger datasets and batch inference

---

## Author

Neeta

---

## License

This project is intended for educational and research purposes only.
