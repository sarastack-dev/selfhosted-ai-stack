# Self-Hosted AI Stack (Ollama + Open WebUI + Traefik v3)

[![Validate Compose](https://github.com/sarastack-dev/selfhosted-ai-stack/actions/workflows/ci.yml/badge.svg)](https://github.com/sarastack-dev/selfhosted-ai-stack/actions/workflows/ci.yml)
![Docker Compose](https://img.shields.io/badge/Docker%20Compose-v2-2496ED?logo=docker&logoColor=white)
![Traefik v3](https://img.shields.io/badge/Traefik-v3%20SSL-24A1C1?logo=traefikproxy&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

Deploy a private, ChatGPT-style local LLM workspace on any Linux VPS or GPU server (RunPod, Hetzner, DigitalOcean) with automatic Let's Encrypt HTTPS and an isolated inference network.

## Architecture

```mermaid
flowchart LR
    U[User Browser] -->|HTTPS :443| T[Traefik v3 + Let's Encrypt]
    T -->|web network| W[Open WebUI :8080]
    W -->|internal network only| O[Ollama Engine :11434]
    O --- V[(ollama_data volume)]
    W --- D[(open_webui_data volume)]
```

## Security & Operations Highlights
- **Zero public exposure for Ollama:** Port `11434` is never published to the host or internet—only reachable by Open WebUI on the `internal` Docker network.
- **Automatic TLS:** HTTP (`:80`) redirects to HTTPS (`:443`) with automated Let's Encrypt certificates.
- **CPU & NVIDIA GPU ready:** One base compose file for CPU VPS plans plus a drop-in `docker-compose.gpu.yml` override for CUDA servers.
- **Locked-down signups:** `ENABLE_SIGNUP=false` by default after creating the first admin account.

## Quick Start

1. Configure environment variables:
   ```bash
   cp .env.example .env
   openssl rand -hex 32   # paste into WEBUI_SECRET_KEY
   ```

2. Launch on a **CPU VPS**:
   ```bash
   docker compose up -d
   ```
   Or launch on an **NVIDIA GPU server** (requires NVIDIA Container Toolkit):
   ```bash
   docker compose -f docker-compose.yml -f docker-compose.gpu.yml up -d
   ```

3. Pull your first model inside Ollama:
   ```bash
   docker exec ollama ollama pull llama3.2:3b
   ```

4. Open `https://chat.example.com` and create the initial admin account.

## Useful Maintenance Commands
```bash
# Inspect service health
docker compose ps

# Follow reverse proxy and WebUI logs
docker compose logs -f traefik open-webui

# Update images safely
docker compose pull && docker compose up -d
```
