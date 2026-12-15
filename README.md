# build-llama-cpp

A local workspace for building llama.cpp and running local GGUF models.

## Checkout and build

```sh
git submodule update --init llama.cpp
task release:configure
task release:build
```

## Server tasks

Models are started with `llama-server -hf ...`, so model files do not need to be committed or placed under this repository. On first run, llama.cpp downloads the GGUF files into its cache.

| Task | Use | Hugging Face model |
| --- | --- | --- |
| `task server:lfm25-jp` | Japanese chat | `LiquidAI/LFM2.5-1.2B-JP-202606-GGUF:Q4_K_M` |
| `task server:lfm3-1.7b` | Lightweight multilingual chat and tool use | `LiquidAI/LFM3-1.7B-GGUF:Q4_K_M` |
| `task server:hy-mt3-1.8b` | Fast translation | `tencent/Hy-MT3-1.8B-GGUF:Q4_K_M` |
| `task server:hy-mt3-7b` | Higher-quality translation | `tencent/Hy-MT3-7B-GGUF:Q4_K_M` |
| `task server:gemma4-12b-qat` | General chat and multimodal input | `google/gemma-4-12B-it-qat-q4_0-gguf:Q4_0` |

Run one task at a time on the default port. Use `build/bin/llama-server --cache-list` to see downloaded models.

For [Hy-MT3](https://huggingface.co/tencent/Hy-MT3-7B-GGUF), specify the target language in the user message. For example, send the following prompt without a system message.

```text
Translate the following text into Japanese. Output only the translation.

The meeting has been moved to Friday.
```

## Serving models with llama-server

`llama-server` exposes an OpenAI-compatible API.
The default local endpoint is `http://127.0.0.1:9931/v1`. For Open WebUI running in Docker, use `http://host.docker.internal:9931/v1` if the host server is reachable from the container.

Important options:

- `--host 0.0.0.0`: listen on all interfaces so Docker containers can reach the host server.
- `--port <port>`: server port used in the Open WebUI connection URL.
- `--hf-repo <repo>:<quant>` / `-hf <repo>:<quant>`: download and run a GGUF model from Hugging Face.
- `--model <path>` / `-m <path>`: local GGUF model file, if using a manually downloaded model.
- `--alias <name>`: model id returned by `/v1/models`; this is the name shown in Open WebUI.
- `--ctx-size <tokens>`: context window size for chat requests.
- `--gpu-layers all`: offload all possible layers to GPU/Metal.
- `--jinja`: use the model chat template; important for chat, reasoning, and tool-use behavior.
- `--reasoning on`, `--reasoning-budget <tokens>`, `--reasoning-format deepseek-legacy`: thinking/reasoning settings when the model supports them.

Example:

```sh
task server:lfm25-jp
```

## Run Open Web UI

```sh
cp .env.example .env
task open-web-ui:up:detach
task open-web-ui:logs
```

Open [http://localhost:3000](http://localhost:3000).
