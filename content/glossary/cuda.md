+++
title = "CUDA"
summary = "NVIDIA's software for putting its graphics chips to work on AI math. Nearly every model is trained on it, which is a big part of why NVIDIA owns the field."
category = "GPU compute & backends"
related = ["metal", "vulkan", "ggml", "cudnn-cublas"]
plain = "The translator that lets AI software talk to NVIDIA graphics cards. NVIDIA's chips are the industry-standard engines for AI, and CUDA is the language nearly everyone uses to drive them."
image = "/glossary-img/cuda.webp"
image_alt = "A mid-century screenprint: a black steam locomotive with green trim thunders along rails through a city of glowing circuit boards - the engine nearly all AI runs on."
tags = ["cuda", "cudnn-cublas", "ggml", "gguf", "local-inference", "machine-learning"]
semantic_id = "v2:H-hjwKXw3OgW1jDQxyAcYfgI0dK_-N1K"
+++
**CUDA** (Compute Unified Device Architecture) is NVIDIA's software platform for running
general-purpose number-crunching, not just graphics, on NVIDIA GPUs. It's the default
engine for machine learning: rather than write low-level GPU code yourself, you almost always
lean on libraries like cuDNN and cuBLAS (see [cuDNN / cuBLAS](/glossary/cudnn-cublas/)) and the CUDA-powered builds of
PyTorch and TensorFlow, which spread the work across the GPU's thousands of cores. NVIDIA's
grip on the field comes less from the chips than from this software head start, the mature
ecosystem everyone targets first. The catch: CUDA is NVIDIA-only. It won't run on Apple, AMD,
or Intel GPUs, which is exactly the gap [Metal](/glossary/metal/) and [Vulkan](/glossary/vulkan/) fill on other hardware. In
the local-inference world, [GGML](/glossary/ggml/) ships a CUDA backend so `.gguf` models can hand work to an
NVIDIA GPU instead of grinding away on the CPU.
