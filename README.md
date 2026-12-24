# Local Banking RAG PoC

Local Retrieval-Augmented Generation (RAG) proof of concept using:

- AnythingLLM
- Ollama
- Weaviate
- Docker Compose

The system is designed to run fully locally and can be restored in an offline / air-gapped environment.

---

## Architecture

```text
AnythingLLM
  ├── LLM provider: Ollama
  ├── Embedding provider: Ollama
  └── Vector database: Weaviate
```
## Models
    LLM: mistral:7b
    Embedding model: nomic-embed-text

## Requirements
    Docker
    Docker Compose

## Deployment Artifacts

The Docker image archive (about 6 GB) is stored separately from this repository. Access is available on request. The repository contains the Docker Compose configuration and restoration instructions.

Before moving to an offline host, prepare the following files in `offline/`:

- `docker-images.tar` — Docker images for the services
- `anythingllm-data.tar.gz` — workspace and application settings
- `ollama-models.tar.gz` — language and embedding models
- `weaviate-data.tar.gz` — vector index

The restore commands also require the `alpine` image. If it is missing from the archive, transfer it separately. Supply the local `.env` file before starting Docker Compose.

Once configured, Ollama runs both embedding and answer generation locally, so these steps do not require external LLM APIs.

## Offline Setup & Run
###  1. Load Docker images: 

`docker load -i offline/docker-images.tar`

### 2. Create Docker Volumes:

`docker volume create banking_rag_poc_anythingllm_storage`

`docker volume create banking_rag_poc_ollama_storage`

`docker volume create banking_rag_poc_weaviate_storage`

### 3. Restore Application data

- AnythingLLM (workspace, settings, branding)

```bash
docker run --rm \
-v banking_rag_poc_anythingllm_storage:/data \
-v "$(pwd)/offline:/backup" \
alpine \
sh -c "tar xzf /backup/anythingllm-data.tar.gz -C /data"
```

- Ollama models (LLM + embeddings)

```bash
docker run --rm \
-v banking_rag_poc_ollama_storage:/data \
-v "$(pwd)/offline:/backup" \
alpine \
sh -c "tar xzf /backup/ollama-models.tar.gz -C /data"
```
- Weaviate (vector index)

```bash
docker run --rm \
-v banking_rag_poc_weaviate_storage:/data \
-v "$(pwd)/offline:/backup" \
alpine \
sh -c "tar xzf /backup/weaviate-data.tar.gz -C /data"
```

## 4. Start system
`docker compose up -d`

## Access
http://localhost:3001

## Demo Questions
- What is the price for second debit card for private clients?
- What are the fees for investments?
- What are the prices for mortgage loans?
- Which types of clients bank classifies?
- How bank does provide investment advices?


