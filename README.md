# Project 7 – Ship a Model in a Box

**Student Name:** Gokul Krishna Sai

## Project Description

This project demonstrates the deployment of a local Large Language Model (LLM) using Docker Compose. The application consists of a FastAPI service that communicates with an Ollama backend through an OpenAI-compatible API. Open WebUI provides a browser-based interface for interacting with the model.

The project demonstrates:

- Docker Compose orchestration
- FastAPI application deployment
- Ollama local language model
- Open WebUI integration
- Named Docker volumes
- Multi-stage Docker builds
- Non-root container execution
- Docker HEALTHCHECK
- End-to-end inference

---

## Project Files

```
Dockerfile
compose.yaml
app.py
requirements.txt
smoke_test.sh

REPORT.docx
DECISION.docx
REVIEW.docx
```

---

## Build the Project

```bash
docker compose up -d --build
```

---

## Download the Model

```bash
docker compose exec ollama ollama pull llama3.2:3b
```

---

## Verify the Model

```bash
docker compose exec ollama ollama list
```

---

## Health Check

```bash
curl http://localhost:8000/health
```

Expected output

```json
{
  "status":"ok",
  "backend":"http://ollama:11434",
  "model":"llama3.2:3b"
}
```

---

## End-to-End Inference

```bash
curl -X POST http://localhost:8000/explain \
-H "Content-Type: application/json" \
-d "{\"reference\":\"Matthew 28:19\",\"question\":\"What command is given in this passage?\"}"
```

---

## Open WebUI

Open your browser and navigate to:

```
http://localhost:3000
```

---

## Docker Images

```bash
docker images
```

---

## Smoke Test

```bash
./smoke_test.sh
```

---

## Author

**Gokul Krishna Sai**