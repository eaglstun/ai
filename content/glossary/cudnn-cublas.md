+++
title = "cuDNN / cuBLAS"
summary = "NVIDIA's libraries of pre-tuned math routines (matrix multiplies, convolutions, attention) that AI frameworks call instead of writing their own fast GPU code."
category = "GPU compute & backends"
related = ["cuda", "mps", "tensor"]
plain = "NVIDIA's box of pre-tuned math shortcuts. The heavy number-crunching inside AI runs on these ready-made, hand-optimized routines, so nobody has to reinvent the fast way to multiply giant grids of numbers."
image = "/glossary-img/cudnn-cublas.webp"
image_alt = "A cheerful 1950s gouache: a grinning mechanic in overalls opens a red toolbox crammed with ready-made wrenches - the fast tools already built so nobody reinvents them."
tags = ["cuda", "cudnn-cublas", "tooling"]
mentions = ["cuDNN", "cuBLAS"]
semantic_id = "v2:F-tj9CBQ2fsk1wSBwxAdeL2Hy9i5yLcu"
+++
**cuBLAS** and **cuDNN** are NVIDIA's optimized math libraries that sit on top of [CUDA](/glossary/cuda/) and
do the heavy lifting most ML frameworks depend on. **cuBLAS** is NVIDIA's GPU version of BLAS
(Basic Linear Algebra Subprograms), the matrix-multiply and vector routines that make up the
bulk of neural-network math. **cuDNN** (CUDA Deep Neural Network library) is a higher-level
toolkit tuned specifically for deep learning: convolutions, pooling, normalization, attention,
activation functions, and the like. Frameworks such as PyTorch and TensorFlow don't hand-write
GPU code for these. They call cuBLAS and cuDNN, which is a big reason NVIDIA hardware is so
fast and so entrenched. They're NVIDIA's counterpart to Apple's [MPS](/glossary/mps/) (and roughly what a
[Vulkan](/glossary/vulkan/) or [Metal](/glossary/metal/) backend has to rebuild to compete). Both are proprietary,
closed-source NVIDIA libraries, free to use, though cuDNN in particular needs a separate
download and registration from the base CUDA toolkit.
