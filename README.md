# DocChat – RAG-Based Document Question Answering Chatbot 🤖📄

An AI assistant that lets you **upload documents and chat with them**. Built using a Retrieval-Augmented Generation (RAG) pipeline with LangChain, this project combines vector-based semantic search with large language models to deliver accurate, context-grounded answers — directly from your own files.

## 🚀 Features

- 📂 Upload documents in **PDF, DOCX, TXT, or CSV** format
- 🔍 Automatic text chunking and embedding generation
- 🧠 Semantic search over document content using vector stores
- 💬 Conversational Q&A grounded in the uploaded document (reduces hallucination)
- 🔌 Supports multiple LLM providers: **OpenAI, Cohere, Google Generative AI, Hugging Face**
- 🌐 Simple, interactive web interface

## 🛠️ Tech Stack

- **LangChain** – orchestration of the RAG pipeline
- **Vector Database** – for storing and retrieving document embeddings
- **LLM APIs** – OpenAI / Cohere / Google Generative AI / Hugging Face
- **Python**

## 📖 How It Works

1. **Document Loading** – the uploaded file is parsed and split into manageable text chunks
2. **Embedding** – each chunk is converted into a vector representation
3. **Retrieval** – when a question is asked, the most relevant chunks are retrieved via similarity search
4. **Generation** – the retrieved chunks + question are passed to an LLM, which generates a grounded answer

## 🎯 Why This Project

Retrieval-Augmented Generation is one of the most widely used techniques in real-world LLM applications today, powering tools like enterprise knowledge assistants and AI search. This project was built to explore:
- How to connect LLMs to external, up-to-date knowledge sources
- Reducing hallucinations by grounding responses in retrieved content
- Comparing performance across different embedding models and LLM providers

## 🔮 Future Improvements

- Add source citation (highlight exact page/section the answer came from)
- Add a confidence/uncertainty score for each answer
- Support multi-document knowledge bases
- Deploy as a hosted web app (Streamlit Cloud / Hugging Face Spaces)

## 📌 Setup

Refer to the installation steps in this repository to run locally with your preferred LLM provider's API key.

---

*This project was adapted and extended for learning purposes as part of my ML/NLP portfolio.*
