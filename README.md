# One-Command RAG Stack

A containerized Retrieval-Augmented Generation (RAG) application built with **Docker, FastAPI, Qdrant, and Ollama**. It allows users to upload documents and PDF files, retrieve relevant information through vector search, and generate AI-powered answers using a locally running language model.

## Project Overview

This project demonstrates how multiple services can work together in a Docker Compose environment to build an AI-powered document question-answering system.

Users can upload documents, ask questions about their content, and receive answers generated using retrieved document information.

The application has been deployed on AWS EC2 using Docker Compose.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend development |
| FastAPI | REST API |
| Docker | Containerization |
| Docker Compose | Multi-container orchestration |
| Qdrant | Vector database |
| Ollama | Local AI model runtime |
| Qwen 2.5 1.5B | Answer generation |
| Nomic Embed Text | Text embeddings |
| PyPDF | PDF text extraction |

## Features

- Document upload through REST API.
- PDF upload and text extraction.
- Automatic document chunking.
- Vector embedding generation.
- Vector storage using Qdrant.
- Semantic search for relevant document content.
- AI-powered question answering.
- Local LLM execution using Ollama.
- Docker Compose-based service orchestration.
- API health check endpoint.
- AWS EC2 deployment.
- Automated Docker image publishing through GitHub Actions.

## Architecture

```mermaid
flowchart TD
    A[User] --> B[FastAPI]
    B --> C[Document / PDF Upload]
    C --> D[Text Extraction]
    D --> E[Text Chunking]
    E --> F[Nomic Embeddings]
    F --> G[Qdrant Vector Database]
    A --> H[Ask a Question]
    H --> B
    B --> G
    G --> I[Relevant Context]
    I --> J[Ollama - Qwen 2.5]
    J --> K[AI Generated Answer]
    K --> A
```

## Project Structure

```text
dockerized-rag-stack/
│
├── app/
│   ├── __init__.py
│   └── main.py
│
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── docker-publish.yml
│
├── .dockerignore
├── .env.example
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── README.md
```

## Prerequisites

Install the following before running the project:

- Docker Desktop
- Docker Compose
- Git

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/muhammadsuleman23/dockerized-rag-stack.git
cd dockerized-rag-stack
```

### 2. Configure Environment Variables

Create your local `.env` file using the example:

```bash
cp .env.example .env
```

On Windows PowerShell, use:

```powershell
Copy-Item .env.example .env
```

### 3. Build and Start the Services

```bash
docker compose up -d --build
```

### 4. Download the AI Models

```bash
docker compose exec ollama ollama pull nomic-embed-text
docker compose exec ollama ollama pull qwen2.5:1.5b
```

### 5. Check Running Containers

```bash
docker compose ps
```

## Application URLs

### Local Development

| Service | URL |
|---|---|
| FastAPI Swagger UI | http://localhost:8000/docs |
| API Health Check | http://localhost:8000/health |
| Qdrant Dashboard | http://localhost:6333/dashboard |

### AWS EC2 Deployment

| Service | URL |
|---|---|
| FastAPI Swagger UI | http://3.81.230.28:8000/docs |
| API Health Check | http://3.81.230.28:8000/health |

**Note:** AWS access is restricted to the configured administrator IP address. The EC2 public IP may change if the instance is stopped and restarted without an Elastic IP.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Application information |
| GET | `/health` | Health check |
| POST | `/documents` | Upload text document |
| POST | `/documents/pdf` | Upload PDF document |
| POST | `/ask` | Ask questions about uploaded documents |

## Testing the Application

Open the Swagger UI:

http://localhost:8000/docs

### Upload a PDF

Use `POST /documents/pdf` to upload a text-based PDF.

### Ask a Question

Example request for `POST /ask`:

```json
{
  "question": "What technical skills are mentioned in my CV?",
  "top_k": 5
}
```

The API retrieves relevant document chunks from Qdrant and uses the local Qwen model to generate an answer.

## CI/CD Pipeline

GitHub Actions is configured to automate project validation and Docker image publishing.

### Continuous Integration

The CI workflow performs:

- Repository checkout.
- Python 3.12 setup.
- Dependency installation.
- Python syntax validation.
- Docker image build verification.

### Docker Hub Publishing

The Docker publishing workflow:

- Authenticates with Docker Hub using GitHub Secrets.
- Builds the Docker image.
- Publishes the image to Docker Hub.
- Creates `latest` and commit-based image tags.

**Docker Hub Repository:**

https://hub.docker.com/repository/docker/muhammadsuleman23/dockerized-rag-stack

## AWS EC2 Deployment

The application has been successfully deployed on an AWS EC2 Ubuntu server.

### Cloud Infrastructure

| Component | Configuration |
|---|---|
| Cloud Provider | AWS |
| Compute Service | Amazon EC2 |
| Operating System | Ubuntu Server 24.04 LTS |
| Instance Type | m7i-flex.large |
| vCPU | 2 |
| Memory | 8 GiB |
| Storage | 30 GiB gp3 |
| Container Runtime | Docker |
| Orchestration | Docker Compose |

### Deployed Services

- FastAPI application
- Qdrant vector database
- Ollama local AI runtime
- Qwen 2.5 1.5B language model
- Nomic Embed Text embedding model

### Deployment Process

1. Created an Ubuntu EC2 instance.
2. Connected to the instance using SSH.
3. Installed Docker and Docker Compose.
4. Pulled the application image from Docker Hub.
5. Configured services using Docker Compose.
6. Downloaded the required AI models.
7. Started all application containers.
8. Verified deployment using the API health endpoint.

### Deployment Verification

The AWS deployment was verified using:

- FastAPI health endpoint.
- Swagger UI.
- Docker container status.
- Application startup logs.

### Security Configuration

- SSH access restricted to the administrator's IP.
- Application testing port restricted to the administrator's IP.
- Qdrant and Ollama ports are not publicly exposed.
- Private SSH key is stored locally and excluded from GitHub.

**Note:** The current deployment uses HTTP for testing. HTTPS and production authentication are future improvements.

## Current Limitations

- Scanned/image-only PDFs are not supported because OCR has not been implemented.
- AI responses depend on the information available in uploaded documents.
- HTTPS and production authentication are not currently configured.
- Monitoring and logging can be improved further.

## Future Improvements

- Automated testing.
- OCR support for scanned PDFs.
- Improved monitoring and logging.
- HTTPS and production authentication.
- Further cloud infrastructure improvements.

## Author

**Muhammad Suleman**

GitHub: https://github.com/muhammadsuleman23

---

Built as a hands-on project to demonstrate Docker, container orchestration, REST APIs, vector databases, CI/CD automation, AWS deployment, and local AI integration.