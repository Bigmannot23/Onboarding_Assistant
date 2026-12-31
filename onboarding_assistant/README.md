# Onboarding Assistant | 2025 prototype

The prototype indexes Markdown documents, retrieves relevant passages with FAISS and supplies them to a model to draft an answer.

## Processing a question

The [indexer](index_embeddings.py) reads files in the [example knowledge base](knowledge_base/) and builds a similarity index. The [interface](app.py) searches for relevant passages, then asks a model to compose an answer.

## Data handling

Model requests can transmit text to an external service. Use only non-sensitive, approved documents and questions. The original dependencies may require updates.

The included checks cover documentation and configuration. The archive provides no measured FAQ resolution rate, onboarding time or support hours saved.

[Historical setup](OPERATOR_README.md) · [Project overview](../README.md)
