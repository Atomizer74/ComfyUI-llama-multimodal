# ComfyUI llama multimodal

![Thumbnail](./docs/icon.svg)

[English](./README.md) | [한국어](./README.KO.md)

> **Maintenance note:** This repository is a personal fork of [craftingmod/ComfyUI-llama-multimodal](https://github.com/craftingmod/ComfyUI-llama-multimodal). It is maintained with AI assistance under the repository owner's direction. AI-assisted contributions are reviewed and tested as part of the maintenance process; the original upstream project remains credited as the foundation. See the [AI-assisted llama.cpp modernization plan](./docs/agents/LLAMA_CPP_MODERNIZATION.md) for the current goals and development approach.

LLM and multimodal nodes for ComfyUI.

Pass images of different sizes, video, and audio to multimodal LLMs through `llama.cpp`, with control over model loading and generation settings. Limited support for `CLIP` and `Ollama` is also available.

Useful for writing video prompts, describing media, and translating text.

## Supported Runtimes

* `llama.cpp`: Connect to an HTTP(S) server or use the `llama` executable on your `PATH`.
* `CLIP`: Basic support for ComfyUI CLIP models with media of different resolutions.
* `Ollama`: Basic support for multiple images. Audio and video are not supported.

If `llama` is not on your `PATH`, download it from Settings → llama-multimodal → Download llama.cpp.

For local GGUF models, place the model and its matching multimodal projector (`mmproj`) in `ComfyUI/models/LLM`.

Image, video, and audio support depends on the selected model.

## Examples

![Vision example](./workflows/llamacpp_vision.avif)

[Download workflow](./workflows/llamacpp_vision.json)

Generate text from multiple media inputs using a vision LLM.

More examples are available in [EXAMPLES.md](./workflows/EXAMPLES.md).

## Install

Requires ComfyUI 0.19.3 or later.

* ComfyUI Manager

Search for `llama multimodal` and install `ComfyUI-llama-multimodal`.

* Comfy CLI

```sh
comfy node install ollama-image-list
```

* Manual install

```sh
cd ComfyUI/custom_nodes
git clone https://github.com/craftingmod/ComfyUI-llama-multimodal.git
```

## Development

After cloning the repository as described under Manual install, open the repository directory and run:

```sh
uv venv .venv
./.venv/Scripts/Activate
uv sync
bun install
```

Then build the frontend:

```sh
bun run build
```

More scripts are available in [package.json](./package.json).
