# Gen AI Evaluation and Governance

Evaluate a Gen AI application by checking the quality of its answers, the evidence behind them, and the actions it takes. This module focuses on MLflow 3 evaluation and how to choose scorers for a task.

## Evaluation with MLflow

The course introduces `mlflow.genai.evaluate()` around three inputs.

| Input | Purpose |
| --- | --- |
| Evaluation dataset | Contains representative requests. Labeled examples include expected answers or other reference data. Unlabeled examples contain inputs without a reference answer. |
| Prediction function | Runs the application on each input and returns its output for scoring. |
| Scorers | Check model behavior. Code-based scorers implement deterministic checks, while LLM judges assess qualities such as relevance or tone. |

Benchmarks help measure general capabilities. A domain-specific dataset lets you cover the terminology, tools, and edge cases of your application. The course shows how to create a dataset with `mlflow.genai.datasets.create_dataset()` and add examples with `merge_records()`.

## RAG evaluation

| Scorer | Question it checks | What it compares |
| --- | --- | --- |
| Answer relevance | Does the response address the user's question? | Answer and query |
| Answer correctness | Does the response agree with the expected answer? | Answer and expected answer |
| Retrieval relevance | Do the retrieved passages relate to the query? | Retrieved context and query |
| Retrieval groundedness | Do the retrieved passages support the claims in the response? | Answer and retrieved context |
| Retrieval sufficiency | Does the retrieved context contain enough information to produce the expected answer? | Retrieved context and expected answer |
| Retrieval recall | Did retrieval capture the expected evidence? | Retrieved context and expected context |

## Custom and task-specific scoring

- **Guidelines judges** apply natural-language criteria as pass/fail checks. For example, a customer service response should explain whether an item is available and give the next step.
- **Code-based scorers** check rules such as whether a checkout link appears only when the inventory result shows sufficient stock.
- **BLEU** is a reference-based translation metric that uses n-gram overlap. **ROUGE** is commonly used for summaries and measures overlap with a reference summary. ROUGE-L uses the longest common subsequence.

## Study example

Build an evaluation set for the [customer service chatbot](../AI%20Agent%20Development/README.md) with a product inquiry, a purchase for an available item, and a purchase for an unavailable item. Score the inquiry against the retrieved product information. For the purchase cases, check whether the next action matches the inventory result.

## Course material

- [Gen AI Model Evaluation](11_GenAl_Model_Evaluation.pdf)
