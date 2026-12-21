\# One-Command RAG Stack



A containerized Retrieval-Augmented Generation (RAG) application built with \*\*Docker, FastAPI, Qdrant, and Ollama\*\*. It allows users to upload documents and PDF files, retrieve relevant information through vector search, and generate AI-powered answers using a locally running language model.



\## Project Overview



This project demonstrates how multiple services can work together in a Docker Compose environment to build a local AI-powered document question-answering system.



Users can upload documents, ask questions about their content, and receive answers generated using retrieved document information.



\## Technology Stack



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



\## Features



\- Document upload through REST API.

\- PDF upload and text extraction.

\- Automatic document chunking.

\- Vector embedding generation.

\- Vector storage using Qdrant.

\- Semantic search for relevant document content.

\- AI-powered question answering.

\- Local LLM execution using Ollama.

\- Docker Compose-based service orchestration.

\- API health check endpoint.



\## Architecture



```mermaid

flowchart TD

&#x20;   A\[User] --> B\[FastAPI]

&#x20;   B --> C\[Document / PDF Upload]

&#x20;   C --> D\[Text Extraction]

&#x20;   D --> E\[Text Chunking]

&#x20;   E --> F\[Nomic Embeddings]

&#x20;   F --> G\[Qdrant Vector Database]

&#x20;   A --> H\[Ask a Question]

&#x20;   H --> B

&#x20;   B --> G

&#x20;   G --> I\[Relevant Context]

&#x20;   I --> J\[Ollama - Qwen 2.5]

&#x20;   J --> K\[AI Generated Answer]

&#x20;   K --> A

```



\## Project Structure



```text

dockerized-rag-stack/

│

├── app/

│   ├── \_\_init\_\_.py

│   └── main.py

│

├── .dockerignore

├── .env.example

├── .gitignore

├── Dockerfile

├── docker-compose.yml

└── requirements.txt

```



\## Prerequisites



Install the following before running the project:



\- Docker Desktop

\- Docker Compose

\- Git



\## Installation and Setup



\### 1. Clone the repository



```bash

git clone https://github.com/muhammadsuleman23/dockerized-rag-stack.git

cd dockerized-rag-stack

```



\### 2. Configure environment variables



Create your local `.env` file using the example:



```bash

cp .env.example .env

```



On Windows PowerShell, use:



```powershell

Copy-Item .env.example .env

```



\### 3. Build and start the services



```bash

docker compose up -d --build

```



\### 4. Download the AI models



```bash

docker compose exec ollama ollama pull nomic-embed-text

docker compose exec ollama ollama pull qwen2.5:1.5b

```



\### 5. Check running containers



```bash

docker compose ps

```



\## Application URLs



| Service | URL |

|---|---|

| FastAPI Swagger UI | http://localhost:8000/docs |

| API Health Check | http://localhost:8000/health |

| Qdrant Dashboard | http://localhost:6333/dashboard |



\## API Endpoints



| Method | Endpoint | Description |

|---|---|---|

| GET | `/` | Application information |

| GET | `/health` | Health check |

| POST | `/documents` | Upload text document |

| POST | `/documents/pdf` | Upload PDF document |

| POST | `/ask` | Ask questions about uploaded documents |



\## Testing the Application



Open the Swagger UI:



http://localhost:8000/docs



\### Upload a PDF



Use `POST /documents/pdf` to upload a text-based PDF.



\### Ask a Question



Example request for `POST /ask`:



```json

{

&#x20; "question": "What technical skills are mentioned in my CV?",

&#x20; "top\_k": 5

}

```



The API retrieves relevant document chunks from Qdrant and uses the local Qwen model to generate an answer.



\## Current Limitations



\- Scanned/image-only PDFs are not supported because OCR has not been implemented.

\- AI responses depend on the information available in uploaded documents.

\- The application currently runs locally through Docker Compose.



\## Future Improvements



\- GitHub Actions CI/CD integration.

\- AWS cloud deployment.

\- Automated testing.

\- OCR support for scanned PDFs.

\- Improved monitoring and logging.



\## Author



\*\*Muhammad Suleman\*\*



GitHub: https://github.com/muhammadsuleman23



\---



Built as a hands-on project to demonstrate Docker, container orchestration, REST APIs, vector databases, and local AI integration.

