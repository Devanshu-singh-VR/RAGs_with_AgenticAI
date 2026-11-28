<img width="777" height="166" alt="image" src="https://github.com/user-attachments/assets/4b5630b7-13ac-449e-8701-8e9fd24ced5e" />


# Retrieval-Augmented Generation (RAG) Projects

This repository contains implementations of different Retrieval-Augmented Generation (RAG) pipelines, exploring document processing, embedding generation, vector databases, semantic retrieval, and LLM-based response generation.

The projects explore different approaches to building RAG systems, from custom retrieval pipelines to agentic workflows and managed retrieval solutions.

## Projects

### 1. [Agentic RAG with LangGraph](https://github.com/Devanshu-singh-VR/RAGs_with_AgenticAI/blob/main/notebook/agentic_rag.ipynb)
- Implemented a state-based RAG workflow using LangGraph.
- Added conditional routing to decide whether document retrieval is required before generating an answer.
- Connected retrieval and generation nodes using a graph-based workflow.

### 2. [RAG with ChromaDB](https://github.com/Devanshu-singh-VR/RAGs_with_AgenticAI/blob/main/notebook/pdf_loader.ipynb)
- Developed a custom PDF ingestion and text-chunking pipeline.
- Generated embeddings using Sentence Transformers.
- Stored document embeddings in ChromaDB and implemented similarity-based retrieval.
- Implemented retrieval filtering and context-based answer generation.

### 3. [RAG with MongoDB Atlas Vector Search](https://github.com/Devanshu-singh-VR/RAGs_with_AgenticAI/blob/main/notebook/mongoRAG.ipynb)
- Built a document processing pipeline using PyPDFLoader and text chunking.
- Generated embeddings using OpenAI embedding models.
- Stored embeddings and document chunks in MongoDB Atlas.
- Implemented vector similarity search using MongoDB Atlas Vector Search.

### 4. [RAG with OpenAI File Search](https://github.com/Devanshu-singh-VR/RAGs_with_AgenticAI/blob/main/notebook/openAIRAG.ipynb)
- Implemented a managed RAG pipeline using OpenAI Vector Stores and File Search.
- Uploaded and indexed PDF documents for semantic retrieval.
- Integrated document retrieval with LLM-based answer generation using the OpenAI Responses API.

## RAG Pipeline

The implementations explore the following core components:

1. **Document Ingestion:** Loading PDF documents.
2. **Text Chunking:** Splitting documents into smaller chunks for retrieval.
3. **Embedding Generation:** Converting text into numerical vector representations.
4. **Vector Storage:** Storing embeddings in vector databases.
5. **Semantic Retrieval:** Retrieving relevant document chunks based on user queries.
6. **Response Generation:** Using retrieved context to generate answers through LLMs.

## Technologies Used

- Python
- LangChain
- LangGraph
- OpenAI API
- Sentence Transformers
- ChromaDB
- FAISS
- MongoDB Atlas Vector Search
- Groq

## Learning Objectives

- Understand the end-to-end RAG architecture.
- Explore different embedding models and vector databases.
- Implement semantic search and document retrieval.
- Experiment with conditional retrieval workflows using LangGraph.
- Compare custom-built retrieval pipelines with managed RAG solutions.

## Disclaimer

This repository is intended for learning and experimentation with different RAG architectures and implementations.
