# Local AI Stack

A lightweight local AI setup running **Ollama** as the inference engine and **Open WebUI** as a browser-based chat interface.

## Architecture

```
┌─────────────────┐       ┌─────────────────────────────┐
│     Browser     │       │       Docker Container      │
│ localhost:3000  │◄─────►│  Open WebUI (port 8080)     │
└─────────────────┘       └────────────┬────────────────┘
                                       │
                          host.docker.internal:11434
                                       │
                          ┌────────────▼────────────┐
                          │         Ollama          │
                          │   (native macOS app)    │
                          │    localhost:11434      │
                          └─────────────────────────┘
```

## Prerequisites

- **macOS** (tested on Apple Silicon)
- **Homebrew**: https://brew.sh
- **Docker Desktop**: `brew install --cask docker`
- **Ollama**: `brew install ollama`

## Quick Start

1. **Start Ollama:**
   ```bash
   ollama serve &
   ```

2. **Pull a model:**
   ```bash
   ollama pull llama3.2
   ```

3. **Start Open WebUI:**
   ```bash
   docker compose up -d
   ```

4. **Open in browser:** http://localhost:3000

## Commands

| Action | Command |
|--------|---------|
| Start stack | `docker compose up -d` |
| Stop stack | `docker compose down` |
| View logs | `docker logs -f open-webui` |
| Start Ollama | `ollama serve &` |
| Stop Ollama | `pkill ollama` |
| List models | `ollama list` |
| Pull new model | `ollama pull <model-name>` |

## Popular Models

| Model | Command | Size |
|-------|---------|------|
| Llama 3.2 (3B) | `ollama pull llama3.2` | ~2GB |
| Mistral 7B | `ollama pull mistral` | ~4GB |
| Code Llama | `ollama pull codellama` | ~4GB |
| Phi-3 | `ollama pull phi3` | ~2GB |

Browse all models: https://ollama.com/library

## Data Persistence

- **Chat history & settings:** Stored in Docker volume `local-ai-stack_open-webui-data`
- **Model weights:** Stored in `~/.ollama/models`

## Troubleshooting

**"No models available" in Open WebUI:**
- Ensure Ollama is running: `curl http://localhost:11434/api/version`
- Pull a model: `ollama pull llama3.2`

**Container won't start:**
- Ensure Docker Desktop is running
- Check logs: `docker logs open-webui`

**Connection refused:**
- Verify Ollama is running on port 11434
- Restart the container: `docker compose restart`

## Related Projects

- [Ollama](https://github.com/ollama/ollama) - Local LLM inference engine
- [Open WebUI](https://github.com/open-webui/open-webui) - Browser-based chat interface

## License

MIT
