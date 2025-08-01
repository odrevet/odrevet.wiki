
# Ports

* UI on 8000
* Text generation on 8001
* Speech on 8002

# Completion

## lamacpp

https://github.com/ggml-org/llama.cpp/blob/master/docs/docker.md

* Get model

Example: Qwen3 14B model

```sh
mkdir -p "$HOME/Documents/models/14B"
curl -L -o "$HOME/Documents/models/8B/Qwen3-14B-Q4_K_M.gguf" "$HOME/Documents/models/8B/Qwen3-14B-Q4_K_M.gguf" "https://huggingface.co/unsloth/Qwen3-14B-GGUF/resolve/main/Qwen3-14B-Q4_K_M.gguf"
```

* Run

```
docker run -v $HOME/Documents/models:/models -p 8001:8000 ghcr.io/ggml-org/llama.cpp:server -m /models/4B/Qwen3-4B-Q4_K_M.gguf --port 8001 --host 0.0.0.0 -n 512
```


## ollama

* Run

 ```sh
docker run -d --gpus=all -v ollama:/root/.ollama -p 8001:11434 --name ollama ollama/ollama
 ```

* Load the model

```sh
docker exec -it ollama ollama run Qwen/Qwen3-4B-GGUF
```

* List models

```sh
docker exec -it ollama ollama list
```


## tests

* Basic request

```
curl -s -X POST http://localhost:8001/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your-api-key" \
  -d '{
    "model": "qwen3:4b",
    "messages": [
      {
        "role": "user",
        "content": "Hello, how are you?"
      }
    ],
    "temperature": 0.7
  }' | jq
```

* Disable thinking
```
curl -X POST http://localhost:8001/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your-api-key" \
  -d '{
    "model": "qwen3:4b", "mode": "chat",
    "messages": [
      {
        "role": "system",
        "content": "Tu t appel robert, Tu es une personne au telephone"
      },
      {
        "role": "user",
        "content": "Bonjour, comment ça va, c''est moi Olivier /no_think"
      }
    ],
    "temperature": 0.7,
    "max_tokens": 100
  }' | jq
  ```

# open web ui


https://github.com/open-webui/open-webui?tab=readme-ov-file#quick-start-with-docker-

Run with cuda support:

```
docker run -d -p 8000:8080 --gpus all --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:cuda
```

# TTS

* Should have openai compatible interface with stream support
* Prefered Dockerized

## Kokoro with fast API

https://docs.openwebui.com/tutorials/text-to-speech/Kokoro-FastAPI-integration


```
docker run --gpus all -p 8002:8880 ghcr.io/remsky/kokoro-fastapi-gpu
```

```sh
curl -X POST http://localhost:8002/v1/audio/speech \
  -H "Authorization: Bearer your_api_key_here" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "tts-1",
    "input": "Je veux manger des croissants",
    "voice": "ff_siwis",
    "response_format": "mp3"
  }' | ffplay -i -
```

## edge tts

https://docs.openwebui.com/tutorials/text-to-speech/openai-edge-tts-integration

Good, but kokoro seems better

* Start server

```sh
docker run -d -p 8002:5050 travisvn/openai-edge-tts:latest
```

* Test

```sh
curl -X POST http://localhost:8002/v1/audio/speech \
  -H "Authorization: Bearer your_api_key_here" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "tts-1",
    "input": "love a dog and  get money",
    "voice": "alloy",
    "response_format": "mp3"
  }' | ffplay -i -
  ```

```sh
curl -X POST http://localhost:8002/v1/audio/speech \
  -H "Authorization: Bearer your_api_key_here" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "tts-1",
    "input": "Bonjour, comment ça va?",
    "voice": "fr-FR-DeniseNeural",
    "response_format": "mp3"
  }' | ffplay -i -
```


## Fish-Speech

Very good but generation a slower than other 

https://github.com/EvilFreelancer/docker-fish-speech-server

```sh
git clone --recurse-submodules https://github.com/EvilFreelancer/docker-fish-speech-server.git
cp docker-compose.dist.yml docker-compose.yml
cd docker-fish-speech-server
docker compose up -d
huggingface-cli download fishaudio/fish-speech-1.5 --local-dir models/fish-speech-1.5/
```

```sh
curl http://localhost:8002/audio/speech \
  -X POST \
  -F model="fish-speech-1.5" -F voice="french" \
  -F input="Salut bande de taré, c'est super l'apres midi" | ffplay -i -
```

# Info and Monitor

* Info

`nvidia-smi`

* Monitor

`nvtop`
