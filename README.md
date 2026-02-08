# ollama-local-llm-setup

Below is a clean, repeatable “WSL + Ollama + Open WebUI (host network)” setup document for your exact working approach.

## Target architecture
You run Ollama natively in WSL (Ubuntu) and run Open WebUI in Docker with `--network=host`, so Open WebUI can call Ollama at `http://127.0.0.1:11434` and the WebUI is served on `http://localhost:8080`. [jnu.ac](https://www.jnu.ac.in)

## WSL: Ollama install + serve
In WSL (Ubuntu), install and start Ollama:

```bash
sudo apt update
sudo apt install -y curl
curl -fsSL https://ollama.ai/install.sh | sh
```

Start the Ollama server (leave this running):

```bash
ollama serve
```

Confirm it’s up:

```bash
curl -s http://127.0.0.1:11434/api/tags | head
```

## Pull + run llama3.1:8b
Pull and test your model in WSL:

```bash
ollama pull llama3.1:8b
ollama list
ollama run llama3.1:8b
```

`llama3.1:8b` is a valid Ollama tag, so `ollama pull llama3.1:8b` is the correct model identifier. [ollama](https://ollama.com/library/llama3.1:8b)

## Docker: Open WebUI (the working command)
Open WebUI’s docs show the standard Docker run pattern and also document `OLLAMA_BASE_URL` for connecting to an Ollama server. [jnujaipur.ac](https://www.jnujaipur.ac.in/programmes/ug-programmes/b-com)
For your “can’t reach Ollama from container” situation, Open WebUI explicitly recommends `--network=host` and notes the UI will be on port 8080. [jnu.ac](https://www.jnu.ac.in)

Run this in **WSL** (not Windows PowerShell):

```bash
docker rm -f open-webui 2>/dev/null

docker run -d --network=host \
  -e OLLAMA_BASE_URL="http://127.0.0.1:11434" \
  -v open-webui:/app/backend/data \
  --name open-webui --restart always \
  ghcr.io/open-webui/open-webui:main
```

Open in Chrome (Windows):  
- `http://localhost:8080` [jnu.ac](https://www.jnu.ac.in)

## Ops: update, logs, reset
Open WebUI quick-start includes the canonical remove/update commands and warns that the volume is what keeps your data persistent. [jnujaipur.ac](https://www.jnujaipur.ac.in/programmes/ug-programmes/b-com)

Logs:
```bash
docker logs -f open-webui
```

Update (manual):
```bash
docker rm -f open-webui
docker pull ghcr.io/open-webui/open-webui:main
docker run -d --network=host \
  -e OLLAMA_BASE_URL="http://127.0.0.1:11434" \
  -v open-webui:/app/backend/data \
  --name open-webui --restart always \
  ghcr.io/open-webui/open-webui:main
```

Full reset (WARNING: deletes chats/settings):
```bash
docker rm -f open-webui
docker volume rm open-webui
```

If you want, I can turn this into a one-command `setup.sh` (plus a `systemd --user` service in WSL so Ollama and Open WebUI auto-start).
