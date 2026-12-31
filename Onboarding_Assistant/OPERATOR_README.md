# Onboarding Assistant | Archive guide

**2025 engineering example**

The prototype indexes Markdown documents, retrieves relevant passages with FAISS and supplies them to a model to draft an answer.

## What to inspect

Read the [indexing code](../onboarding_assistant/index_embeddings.py) and [question flow](../onboarding_assistant/app.py). Both use external model services. Use only approved, non-sensitive example text. The [tests](../onboarding_assistant/tests/test_basic.py) check the knowledge folder and configuration.

## Interpretation

The included checks cover documentation and configuration. The archive provides no measured FAQ resolution rate, onboarding time or support hours saved.

[Project overview](../README.md) · [Evidence notes](proof_of_roi.md) · [Portfolio](https://github.com/Bigmannot23/meta_portfolio)
