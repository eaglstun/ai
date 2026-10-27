+++
title = "GGUF"
summary = "A single-file format for running shrunken (quantized) language models on your own computer. One file holds the weights, the tokenizer, and the instructions for using them."
category = "Local inference & formats"
related = ["mlx", "ggml", "parameters", "rss-sampler", "precision", "quantization", "qwen", "temperature", "open-weights", "checkpoint", "inference"]
plain = "Zipping a model down to fit. AI models are huge; this is like saving a giant photo as a JPEG - one tidy compressed file, shrunk enough to run smoothly on a normal laptop instead of a data-center server."
image = "/glossary-img/gguf.webp"
image_alt = "A 1970s airbrushed sci-fi scene: a giant robot crouches while three technicians pack it into an old leather suitcase - a huge model squeezed into one portable file."
tags = ["gguf", "local-inference", "quantization"]
semantic_id = "v2:oHj_yqn1ltvyyyjlsnIeDf3w7MA_aPXZ"
+++
**GGUF** (GPT-Generated Unified Format) is a single-file format from the
[llama.cpp](https://github.com/ggml-org/llama.cpp) project for sharing and running quantized
large language models, models whose numbers have been shrunk to save space (see
[parameters](/glossary/parameters/)). It replaced the older [GGML](/glossary/ggml/) format. One `.gguf` file packs everything
needed to run the model: the weights, the tokenizer, and metadata like the architecture,
context length, and chat template, so there are no loose config files to juggle. It's built
to load fast and comes in a range of [quantization](/glossary/quantization/) levels (e.g. `Q4_K_M`, `Q5_K_M`, `Q8_0`)
that trade a little accuracy for smaller size and lower memory use, which is how big models
fit on everyday hardware. It's the native format for llama.cpp, Ollama, and LM Studio.
