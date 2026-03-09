# Knowledge Base Q&A System

A Streamlit application that allows users to upload documents, create a vector knowledge base, and perform semantic search.

## Features
- 📁 **File Upload**: Support for PDF, TXT, and DOCX files
- 🔍 **Semantic Search**: Find relevant information using natural language queries
- 💬 **Chat Interface**: Interactive Q&A with source citations
- 🗄️ **Vector Storage**: Persistent vector database with ChromaDB

## Installation
```bash
pip install -r requirements.txt
```

## Usage
```bash
streamlit run app.py
```

## Architecture
1. **Document Processing**: Extract text from uploaded files
2. **Text Chunking**: Split documents into manageable chunks
3. **Embedding Generation**: Create vector representations using Sentence Transformers
4. **Vector Storage**: Store embeddings in ChromaDB with metadata
5. **Retrieval & Generation**: Search relevant chunks and generate answers

## Environment Variables
- `STREAMLIT_SERVER_PORT`: Set custom port (default: 8501)
- `CHROMA_DB_PATH`: Path for persistent vector storage (default: ./chroma_db)