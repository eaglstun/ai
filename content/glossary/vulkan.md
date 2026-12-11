+++
title = "Vulkan"
summary = "An open, works-on-any-brand standard for programming graphics chips. Less finely tuned than NVIDIA's or Apple's own tools, but it runs almost everywhere."
category = "GPU compute & backends"
related = ["cuda", "metal", "ggml"]
plain = "The universal remote. A one-size-fits-all translator that lets AI software talk to graphics chips from any brand - not as finely tuned as NVIDIA's or Apple's own, but it works almost everywhere."
image = "/glossary-img/vulkan.webp"
image_alt = "A cheerful 1950s gouache: a family points remotes at a wall of televisions from every different maker - one universal remote that works almost everywhere."
tags = ["vulkan", "inference", "local-inference", "ggml", "gguf"]
semantic_id = "v2:7vC-2CNyf8NlUTXpqAE5Jf3Fz_n-KOwP"
+++
**Vulkan** is a low-level, cross-platform standard for graphics and GPU computing from the
[Khronos Group](https://www.vulkan.org/), the open, vendor-neutral counterpart to [CUDA](/glossary/cuda/)
and [Metal](/glossary/metal/). It's an open, royalty-free _specification_ rather than a single piece of
software: the spec and reference tooling (headers, validation layers, conformance tests) are
published openly, and the actual drivers range from fully open source (AMD and Intel via Mesa)
to proprietary (NVIDIA's).

Its appeal for ML is exactly that neutrality: one Vulkan compute
backend runs on NVIDIA, AMD, Intel, and many mobile and embedded GPUs, so it's the portable
fallback when you can't count on an NVIDIA card (and thus on CUDA). The trade-offs: it's
lower-level and more verbose to work with, and its ML-library ecosystem is much thinner than
CUDA's, so on NVIDIA hardware it usually delivers less peak speed than CUDA does.

In local
inference, [GGML](/glossary/ggml/) ships a Vulkan backend, which is what lets llama.cpp speed up `.gguf`
models on AMD and Intel GPUs that CUDA and Metal can't touch.
