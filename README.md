# RAG Document Chatbot

## 📌 Description
A simple **Retrieval-Augmented Generation (RAG)** chatbot that answers user questions
**strictly** based on the content of uploaded PDF documents.  
The system retrieves relevant passages and generates a grounded answer with **source references**.

---

## 🎯 Objective
Build a lightweight, useful RAG pipeline demonstrating:
- Document ingestion (PDF → text)
- Text chunking
- Semantic retrieval (embeddings + vector index)
- Controlled answer generation using an LLM API
- Source attribution (citations)

This project is designed for academic learning and portfolio enrichment.

---

## 🧠 System Architecture (RAG Pipeline)
1. **Document Loading**: PDF documents are loaded and converted into text.
2. **Text Chunking**: Documents are split into smaller overlapping chunks.
3. **Embeddings**: Each chunk is transformed into a vector representation using an API-based embedding model.
4. **Vector Store**: Embeddings are indexed in a vector database (**FAISS**).
5. **Retrieval**: The most relevant chunks are retrieved via similarity search (**Top-K**).
6. **Generation**: A Large Language Model (**LLM**) generates answers based only on the retrieved context.
7. **Source Attribution**: Each answer includes references to the source chunks (and pages when available).

---

## 🔧 Technologies Used
- Python
- Google Colab (development)
- Streamlit (simple web UI)
- FAISS (vector indexing)
- LLM API (for embeddings and answer generation)

---

## 📊 Evaluation & Calibration
To improve reliability, multiple configurations were tested:
- Chunk size (e.g., 500 / 800 / 1000)
- Overlap (e.g., 100 / 150)
- Retrieval depth Top-K (e.g., 3 / 4 / 5)

The best configuration was selected through qualitative evaluation of:
- Answer relevance
- Source quality (whether sources truly support the answer)
- Noise level (avoiding irrelevant passages)

---

## 📂 Project Structure
rag-document-chatbot/
├── RAG_Document_Chatbot.ipynb
├── README.md
└── requirements.txt

---

## 🚀 How to Use
1. Upload one or more PDF documents.
2. Ask a question related to the document content.
3. Receive a grounded answer with source references.

---

## 📎 Notes
This project focuses on **system design and integration** rather than model training,
emphasizing real-world usage of Retrieval-Augmented Generation (RAG).
The chatbot is instructed to answer **only** using retrieved document content and
to say when information is not found in the provided sources.
