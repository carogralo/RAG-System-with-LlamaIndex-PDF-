# RAG System with LlamaIndex (PDF Q&A)

This repository demonstrates an end-to-end Retrieval-Augmented Generation (RAG) workflow using LlamaIndex.

The notebook shows how to:
- Ingest a local PDF from a folder (`data/`)
- Chunk/parse the document into nodes
- Create embeddings with OpenAI
- Build a vector index (VectorStoreIndex)
- Run grounded Q&A over the document
- Evaluate generated answers with LlamaIndex evaluators (faithfulness and correctness)

## What’s inside
- `RAGsystem_LlamaIndex.ipynb`  
  Main notebook with the full pipeline and a simple evaluation loop.

## Requirements
- Python 3.10+ recommended
- Jupyter Notebook or Google Colab
- OpenAI API key (costs depend on usage)

## Installation (as used in the notebook)
The notebook installs the required packages with:

```bash
pip install llama-index llama-index-readers-llama-parse
pip install llama-index-readers-file
