<b> Enterprise Healthcare AI Knowledge Assistant</b>

Agentic RAG | Gemini LLM | LangGraph | ChromaDB | FastAPI

An AI-powered healthcare policy knowledge assistant that combines Retrieval-Augmented Generation (RAG) with Agentic AI to retrieve, analyze, and answer questions from enterprise healthcare policy documents with verified source citations.

The system uses Google's Gemini models for response generation, Sentence Transformers for semantic embeddings, ChromaDB for persistent vector storage, and LangGraph for multi-tool agent orchestration.

Project Overview

Healthcare organizations work with large collections of policy documents, claims procedures, coverage guidelines, and provider requirements. Finding accurate information across these documents can be time-consuming.

This project addresses that challenge by building an intelligent knowledge assistant that can:

- Process and index healthcare policy documents.
- Retrieve relevant information using semantic and hybrid search.
- Generate context-aware answers grounded in retrieved documents.
- Provide document-level and page-level source citations.
- Maintain conversational context across multiple interactions.
- Use specialized AI tools to perform multi-step policy analysis.
- Apply security guardrails to reduce prompt injection and sensitive-data exposure.

Note: This is an educational prototype using synthetic healthcare policy documents, not a real healthcare information system.

System Architecture

             User
              |
              v
       Gradio User Interface
              |
              v
         FastAPI Backend
              |
              v
       LangGraph AI Agent
              |
       +------+------+
       | | |
       v v v
    Policy Document Safe
    Search Summary Calculator
       | | |
       +------+------+
              |
              v
      Hybrid Retrieval
              |
       +------+------+
       | |
       v v
   Embeddings Keyword Search
       | |
       +------+------+
              |
              v
        ChromaDB
       Vector Store
              |
              v
       Gemini LLM
              |
              v
    Grounded AI Response
              |
       +------+------+
       | |
       v v
   Citations Guardrails
       | |
       +------+------+
              |
              v
        Final Response

Key Features

1. Document Ingestion and Processing

- Supports PDF and TXT policy documents.
- Extracts text page by page using PyMuPDF.
- Performs text cleaning and validation.
- Preserves document identifiers, versions, page numbers, and source metadata.
- Generates a structured document manifest.

2. Semantic Embeddings and Vector Database

- Uses "all-MiniLM-L6-v2" from Sentence Transformers.
- Generates normalized 384-dimensional embeddings.
- Stores document chunks in ChromaDB.
- Implements persistent vector storage and metadata filtering.
- Supports document-level retrieval and database management.

3. Hybrid Information Retrieval

- Combines semantic similarity and keyword overlap.
- Retrieves relevant policy passages.
- Preserves source provenance for traceable answers.
- Includes configurable similarity thresholds and top-k retrieval.

4. Grounded RAG Pipeline

- Integrates Google's Gemini models.
- Generates answers using retrieved document context.
- Uses structured Pydantic response schemas.
- Provides document names, page numbers, and chunk identifiers.
- Supports retries and model failover.
- Handles unsupported questions through evidence-based refusal.

5. Conversational Memory

- Maintains session-based conversation histories.
- Rewrites follow-up questions into standalone queries.
- Supports isolated conversation sessions.
- Preserves context across multiple interactions.

6. Agentic AI with LangGraph

Implements a multi-tool agent with specialized capabilities:

- Policy Search Tool: Retrieves relevant healthcare policy information.
- Policy Comparison Tool: Compares information across policy documents.
- Document Summarization Tool: Summarizes complete policy documents.
- Safe Calculator Tool: Performs validated arithmetic and date calculations using restricted AST-based operations.

LangGraph orchestrates tool selection and execution to support multi-step policy reasoning.

7. Security and Guardrails

- Prompt injection detection.
- Sensitive-data and PII screening.
- Input validation and query-length restrictions.
- Bounded agent execution.
- Output citation and secret auditing.
- Refusal handling for unsupported or unsafe requests.

8. Evaluation and Benchmarking

- Hit Rate@K and Mean Reciprocal Rank (MRR).
- Chunk-size and overlap comparison.
- Retrieval latency measurement.
- Citation integrity verification.
- Grounded answer and refusal testing.
- Automated security guardrail tests.

9. API and Interactive Interface

- FastAPI backend.
- Gradio-based interactive application.
- Document upload functionality.
- REST endpoints for querying and document management.
- Session reset functionality.
- Audit information, tool traces, and source citations.

10. Deployment and CI/CD Preparation

- Dockerfile generation.
- Requirements management.
- Non-root container configuration.
- GitHub Actions workflow for automated testing and container builds.
- Google Cloud Run deployment configuration.

Technology Stack

Category| Technologies
Programming| Python
LLM| Google Gemini API
LLM Framework| LangChain
Agent Orchestration| LangGraph
Embeddings| Sentence Transformers
Embedding Model| all-MiniLM-L6-v2
Vector Database| ChromaDB
Document Processing| PyMuPDF
Data Validation| Pydantic
Backend| FastAPI
Frontend| Gradio
Evaluation| Pandas, Matplotlib, Pytest
Containerization| Docker
CI/CD| GitHub Actions
Cloud Deployment Target| Google Cloud Run
Development Environment| Google Colab

Project Evaluation

The implementation includes a retrieval benchmark using a golden evaluation dataset, chunk-size ablation, end-to-end groundedness checks, and automated tests.

The following automated tests passed in the recorded notebook execution:

Test| Result
API health endpoint| PASS
Semantic retrieval relevance| PASS
Prompt injection guardrail| PASS
PII/SSN guardrail| PASS
Safe calculator tool| PASS

Additional evaluation scenarios include:

- Answerable policy questions.
- Multi-document retrieval.
- Unsupported and out-of-domain questions.
- Citation verification.
- Grounded answer validation.

Evaluation reports and comparison charts are generated by the notebook.

Repository Structure

Enterprise-Healthcare-AI-Assistant/
│
├── notebook/
│ └── Enterprise_Healthcare_AI_Assistant.ipynb
│
├── src/
│ ├── __init__.py
│ ├── rag_engine.py
│ └── app.py
│
├── data/
│ ├── raw_policies/
│ └── processed/
│
├── chroma_db/
│
├── evaluation/
│ ├── chunk_ablation_results.csv
│ ├── chunk_ablation_chart.png
│ └── e2e_groundedness_report.csv
│
├── tests/
│ └── test_api_and_guardrails.py
│
├── .github/
│ └── workflows/
│ └── ci-cd.yml
│
├── Dockerfile
├── .dockerignore
├── requirements.txt
└── README.md

The repository structure represents the intended packaged application. Generated files should be added after executing the corresponding notebook cells.

Installation and Execution

1. Clone the Repository

git clone https://github.com/YOUR_USERNAME/Enterprise-Healthcare-AI-Assistant.git

cd Enterprise-Healthcare-AI-Assistant

2. Create a Virtual Environment

python -m venv venv

Activate it:

Windows:

venv\Scripts\activate

Linux/macOS:

source venv/bin/activate

3. Install Dependencies

pip install -r requirements.txt

4. Configure Gemini API Key

Create an API key through Google AI Studio.

Set it as an environment variable:

Windows PowerShell:

$env:GEMINI_API_KEY="YOUR_API_KEY"

Linux/macOS:

export GEMINI_API_KEY="YOUR_API_KEY"

Never commit API keys or other secrets to GitHub.

5. Run the Application

uvicorn src.app:app --host 0.0.0.0 --port 8080

Open the interactive application at:

http://localhost:8080

API documentation:

http://localhost:8080/docs

6. Run Automated Tests

pytest -v tests/

7. Build the Docker Image

docker build -t healthcare-agentic-rag .

Run:

docker run -p 8080:8080 \
  -e GEMINI_API_KEY="YOUR_API_KEY" \
  healthcare-agentic-rag

Future Enhancements

- OCR support for scanned PDF documents.
- Advanced reranking using cross-encoder models.
- More comprehensive retrieval and generation evaluation.
- Authentication and role-based access control.
- Improved observability and monitoring.
- Deployment to Google Cloud Run with managed secrets and persistent storage.
- Expanded automated integration and security testing.

Important Disclaimer

This project uses synthetic healthcare policy documents created for educational and demonstration purposes.

It does not process real patient records, provide medical diagnoses, or replace professional healthcare, legal, or insurance advice. The prototype should not be considered production-ready for handling protected health information.

