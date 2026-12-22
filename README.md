# IKEAHome

**Improving IKEA Customer Support with Multi-Intent RAG**

IKEAHome is a group project exploring how retrieval-augmented generation (RAG) can help customer support agents answer compound questions about product dimensions, space fit, and return policies. The system decomposes each question into individual intents, retrieves relevant product and policy records, and generates a single evidence-grounded reply.

[View the project notebook](DSO599_Project_IKEAHome_Notebook.ipynb)

## Workflow

```mermaid
flowchart LR
    A[Customer question] --> B[LLM intent and slot extraction]
    B --> C[Structured retrieval and fit calculations]
    D[Product and return policy records] --> C
    C --> E[Qwen response generation]
    E --> F[Response checks and evaluation]
```

- **Data preparation.** Normalize measurements for 50 IKEA U.S. products, compile 11 return-policy records, and verify the resulting CSV files.
- **Intent decomposition and retrieval.** Validate structured intent JSON, match exact SKUs or product names, calculate fit in a consistent unit, and retrieve applicable return rules. New questions require manual import of the intent model's response.
- **Response generation.** Use Qwen2.5-1.5B-Instruct to produce replies under three prompt configurations.
- **Evaluation.** Compare human and LLM-judge ratings and adjudicate scoring disagreements.

## Experiment design

The experiment tests two questions.

1. Does retrieval improve factual accuracy and coverage of customer requests?
2. Does explicitly providing structured intents and a coverage checklist improve the completeness and reliability of grounded replies?

| Configuration | Model input |
| --- | --- |
| Baseline | Original customer question |
| RAG V1 | Original question, retrieved evidence, and grounding instructions |
| RAG V2 | Same evidence as RAG V1, plus structured intents and instructions to address each intent |

All three configurations use the same model and generation settings across nine fixed test cases containing 13 distinct intents. The evaluation covers 27 generated responses, with typical, multi-intent, ambiguous, and unsupported requests.

## Results

| Metric | Baseline | RAG V1 | RAG V2 |
| --- | ---: | ---: | ---: |
| Intent coverage | 53.70% | 81.48% | 81.48% |
| Factual correctness (0–2) | 0.36 | 1.69 | 1.85 |
| Evidence support (0–2) | N/A | 1.67 | 1.83 |
| Clarification / abstention (0–2) | 1.00 | 1.00 | 1.50 |

The final adjudicated scores show that retrieval improved overall intent coverage by 27.78 percentage points. RAG V2 adds explicit intent instructions and achieves the highest factual correctness and evidence support scores. Both RAG versions have the same overall coverage, and all three configurations achieve 77.78% coverage on the three multi-intent cases.

The experiment also identifies errors involving dimension units, return exclusions, and incomplete clarification requests. These findings support further testing and human review before any customer-facing deployment. Results reflect a small fixed test set with one response per configuration and one AI-judge scoring pass.

## Reproduce the experiment

The notebook includes saved outputs for inspection on GitHub. For a full rerun, download the [supporting archive](DSO599_Project_IKEAHome_Supporting_Files.zip) and place it alongside the notebook. It contains the data, retrieval inputs, response log, answer key, rubric, and evaluation workbooks.

1. Open the notebook in Jupyter or Google Colab using a fresh Python runtime.
2. Ensure pandas, PyTorch, Transformers 4.57.6, openpyxl, and Jinja2 are available.
3. Run all cells. The notebook extracts and checks the supporting files, reproduces the nine retrieval handoffs, loads the pinned Qwen model, replays the original responses, and recalculates the evaluation metrics.

The initial run may require internet access and approximately 3.1 GB of disk space for model weights. The original generation used CPU inference with float32 precision, greedy decoding, and a maximum of 256 new tokens.

## References

- [Happy Endpoint IKEA U.S. product sample](https://huggingface.co/datasets/happyendpoint/ikea-us-products) was used to select products.
- [IKEA U.S.](https://www.ikea.com/us/en/) product pages and customer service policies supplied the measurements and return-policy facts. The project data reflects the November 23, 2026 snapshot.
- [Qwen2.5-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct), revision `989aa7980e4cf806f80c7fef2b1adb7bc71aa306`, was used for response generation.

Third-party data and materials remain subject to the respective providers' terms, including [Happy Endpoint's dataset terms](https://huggingface.co/datasets/happyendpoint/ikea-us-products#terms-of-use) and [IKEA's terms and conditions](https://www.ikea.com/us/en/customer-service/terms-conditions/).
