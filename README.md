# build-llama-cpp

A local workspace for building llama.cpp and running local GGUF models.

## Checkout and build

Install CMake 3.24 or later, Ninja, and [Task](https://taskfile.dev/docs/installation).
On Apple Silicon macOS, the build uses Apple Clang from the Xcode Command Line Tools, ccache, and Metal. Install OpenSSL 3 for HTTPS model downloads.
On Linux (including WSL2), the default build uses CMake's default C/C++ compiler and the CPU backend.
Install the build dependencies on Ubuntu 24.04.

```sh
sudo apt install build-essential cmake ninja-build libssl-dev
```

```sh
git submodule update --init llama.cpp
task release:configure
task release:build
```

Build output goes to `build/` on macOS and `build-linux/` on Linux. The server tasks use the corresponding binary automatically.
To limit build parallelism, run `CMAKE_BUILD_PARALLEL_LEVEL=4 task release:build`.

## AMD GPU build on Linux

Install the [ROCm SDK](https://github.com/ROCm/TheRock/blob/main/RELEASES.md#installing-multi-arch-tarballs) for your GPU, including the HIP compiler, hipBLAS, and rocBLAS. On WSL2, start from a shell with working [ROCDXG support](https://rocm.docs.amd.com/projects/rocm-cli/en/latest/install/wsl.html).
Set `ROCM_PATH` to the SDK directory if you installed it outside `/opt/rocm`.
The commands below target the Radeon RX 9070 XT (`gfx1201`). Use the architecture of your GPU if it differs.

```sh
export ROCM_PATH="$PWD/local/rocm-10.2.0"
task release:configure BACKEND=hip GPU_TARGETS=gfx1201
task release:build BACKEND=hip
LD_LIBRARY_PATH="$ROCM_PATH/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}" \
  build-linux-hip/bin/llama-server --list-devices
task server:lfm25-jp BACKEND=hip
```

HIP artifacts go to `build-linux-hip/`. Pass `BACKEND=hip` to the build, clean, and server tasks to select them. Keep `ROCM_PATH` set when running HIP server tasks so they load the libraries from the SDK used for the build.

## Server tasks

Models are started with `llama-server -hf ...`, so model files do not need to be committed or placed under this repository. On first run, llama.cpp downloads the GGUF files into its cache.

| Task | Use | Hugging Face model |
| --- | --- | --- |
| `task server:lfm25-jp` | Japanese chat | `LiquidAI/LFM2.5-1.2B-JP-202606-GGUF:Q4_K_M` |
| `task server:lfm3-1.7b` | Lightweight multilingual chat and tool use | `LiquidAI/LFM3-1.7B-GGUF:Q4_K_M` |
| `task server:hy-mt3-1.8b` | Fast translation | `tencent/Hy-MT3-1.8B-GGUF:Q4_K_M` |
| `task server:hy-mt3-7b` | Higher-quality translation | `tencent/Hy-MT3-7B-GGUF:Q4_K_M` |
| `task server:gemma4-12b-qat` | General chat and multimodal input | `google/gemma-4-12B-it-qat-q4_0-gguf:Q4_0` |

Run one task at a time on the default port. To see downloaded models, run `build/bin/llama-server --cache-list` on macOS or `build-linux/bin/llama-server --cache-list` on Linux.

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
- `--gpu-layers all`: offload all possible layers when the build has a usable GPU backend.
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
