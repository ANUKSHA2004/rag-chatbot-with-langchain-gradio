# RAG Chatbot with LangChain and Gradio

## Project Overview

An interactive AI-powered chatbot that enables users to upload PDF documents and ask natural language questions. The application uses Retrieval-Augmented Generation (RAG) to retrieve relevant document content and generate context-aware responses through a Gradio web interface.

## Key Features

- Interactive Gradio web interface
- PDF document upload and text extraction
- Recursive text chunking
- Semantic search using vector embeddings
- ChromaDB vector storage
- Context-aware question answering
- IBM watsonx.ai LLM integration

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Application development |
| Gradio | Interactive user interface |
| LangChain | RAG pipeline orchestration |
| IBM watsonx.ai | LLM and embedding integration |
| Mistral Small 3.1 24B | Response generation |
| IBM Granite Embedding | Text embeddings |
| ChromaDB | Vector storage and retrieval |
| PyPDF | PDF document processing |

## System Architecture

```text
PDF Upload through Gradio
          ↓
PDF Document Loader
          ↓
Recursive Text Splitter
          ↓
IBM Granite Embeddings
          ↓
ChromaDB Vector Database
          ↓
Semantic Retrieval
          ↓
Mistral LLM
          ↓
Answer displayed in Gradio
```

## Implementation Details

- Chunk size: 1000 characters
- Chunk overlap: 50 characters
- Maximum new tokens: 256
- Temperature: 0.5
- Retrieval-based question answering
- Gradio application port: 7860

## Repository Structure

```text
rag-chatbot-with-langchain-gradio/
├── qabot.py
├── requirements.txt
├── README.md
├── .gitignore
└── screenshots/
    └── chatbot-demo.png
```

## Installation and Execution

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Configure IBM watsonx.ai credentials and a valid project ID.

Run the application:

```bash
python qabot.py
```

Open the application in your browser:

```text
http://localhost:7860
```

## How to Use

1. Launch the Gradio application.
2. Upload a PDF document.
3. Enter a question related to the document.
4. Click Submit.
5. View the generated response.

## Application Preview

![RAG Chatbot Demo](screenshots/chatbot-demo.png)

## Real-World Applications

- Enterprise knowledge assistants
- Research paper question answering
- HR policy chatbots
- Educational assistants
- Customer support automation
- Intelligent document processing

## Future Enhancements

- Multi-document retrieval
- Conversation memory
- Source citations
- Hybrid search and reranking
- RAG performance evaluation
- Docker deployment
## Author

**Anuksha K**

M.Tech Data Science | SRM Institute of Science and Technology

Generative AI | LLM Engineering | Agentic AI | RAG | Machine Learning
