# LLM Evaluation Harness

A Python-based evaluation harness for testing LLM behavior against predefined expected outputs and recording structured pass/fail results.

## Overview

This project explores systematic evaluation of LLM behavior using repeatable test cases rather than relying on informal prompt-by-prompt testing.

The current implementation uses a simple sentiment-classification agent as the test target. Each test defines an input and expected output, sends the input to the model through the OpenAI API, captures the model's actual response, and records whether the result matches the expected behavior.

The sentiment classifier is intentionally simple: the primary focus of the project is the evaluation process rather than the classifier itself.

## Current Features

- Defines evaluation cases with an input and expected output.
- Sends each test input to the model in a separate API request.
- Captures the model's actual response for each test.
- Records the input, expected output, and actual output together as structured test results.
- Compares actual and expected outputs and records the result as a Boolean pass/fail value.
- Calculates aggregate evaluation metrics, including:
  - Number of tests passed
  - Total number of tests run
  - Overall pass rate
- Prints a summary of evaluation results after the test suite completes.

## How It Works

Each test case contains an input and its expected output:

```python
{
    "input": "Wow, I hate this",
    "expected": "Negative"
}
```

The harness sends each input to the model in a separate request and records the model's response:

```python
{
    "input": "Wow, I hate this",
    "expected": "Negative",
    "actual": "Negative"
}
```

It then compares the actual and expected outputs and records the result:

```python
{
    "input": "Wow, I hate this",
    "expected": "Negative",
    "actual": "Negative",
    "passed": True
}
```

Finally, the individual results are aggregated into summary metrics:

```text
Tests passed: 7 / 7
Pass rate: 100.0%
```

## What I'm Exploring

This project is also a practical exploration of LLM evaluation design: moving from simple expected-vs-actual testing toward identifying behavioral failure patterns, testing adversarial inputs, measuring consistency across repeated runs, and investigating how controlled changes to prompts and context affect model behavior.

## Project Status

This project is under active development. The current version implements the core evaluation loop using a deliberately simple sentiment-classification task.

## Planned Improvements

- **Evaluation categories:** Organize tests into behavioral categories such as basic classification, ambiguity, mixed sentiment, negation, and sarcasm.
- **Adversarial evaluation:** Add prompt-injection and instruction-conflict cases to test whether untrusted user content can alter intended model behavior.
- **Repeated-run testing:** Run the same test suite multiple times and preserve results by run to measure consistency and identify nondeterministic failures.
- **Category-level reporting:** Report pass rates and failure patterns by evaluation category rather than relying only on an overall score.
- **Behavioral experiments:** Compare results across controlled changes to prompts, context, models, and other configuration variables to identify conditions associated with failures.
- **Agent evaluation:** Extend evaluation beyond final text outputs to observable agent behavior such as tool selection, tool arguments, and instruction adherence.

## Built With

- Python
- JupyterLab
- OpenAI API
- `python-dotenv` for local API key management

## Setup

1. Clone this repository and navigate to the project directory.

2. Install the required Python packages:

```bash
pip install -r requirements.txt
```

3. Create a `.env` file in the project directory and add your OpenAI API key:

```text
OPENAI_API_KEY=your_api_key_here
```

4. Open `HarnessProject.ipynb` in JupyterLab and run the notebook cells.

The `.env` file is excluded from version control through `.gitignore`, so API credentials remain local and are not committed to the repository.