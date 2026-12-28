# Third-party components

John is closed source, but it runs on these open-source projects and models. Each one keeps its own license,
which applies to that component. Thank you to their authors.

| Component | What John uses it for | License |
|---|---|---|
| [Ollama](https://github.com/ollama/ollama) | runs the local AI model | MIT |
| [Gemma 4](https://ai.google.dev/gemma) (Google) | the local AI that plans and writes | Gemma license / terms, downloaded by Ollama |
| [NVIDIA Parakeet TDT 0.6B v2](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2), via [parakeet-mlx](https://github.com/senstella/parakeet-mlx) | speech to text | CC-BY-4.0 (model), Apache-2.0 (parakeet-mlx) |
| [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M), via [kokoro-onnx](https://github.com/thewh1teagle/kokoro-onnx) | John's voice | Apache-2.0 (model), MIT (kokoro-onnx) |
| [Silero VAD](https://github.com/snakers4/silero-vad) | detecting speech | MIT |
| [WeSpeaker CAM++](https://github.com/wenet-e2e/wespeaker) | "only my voice" | Apache-2.0 |
| [Smart Turn](https://github.com/pipecat-ai/smart-turn) | knowing when you've finished talking | BSD-2-Clause |
| [ONNX Runtime](https://github.com/microsoft/onnxruntime) | runs the voice models | MIT |
| [fauxmo](https://github.com/n8henrie/fauxmo) | "Alexa, turn on John" | MIT |
| [NumPy](https://numpy.org), [soundfile](https://github.com/bastibe/python-soundfile), [pypdf](https://github.com/py-pdf/pypdf), [websockets](https://github.com/python-websockets/websockets), [requests](https://github.com/psf/requests) | plumbing | BSD / MIT / Apache-2.0 |
| [Anthropic Python SDK](https://github.com/anthropics/anthropic-sdk-python) | optional: asking Claude, only with your OK | MIT |
| [uv](https://github.com/astral-sh/uv) | installs Python for John | MIT / Apache-2.0 |

The models and Python packages are downloaded from their official sources when you install John; they are not
changed.
