+++
title = "MPS"
summary = "Apple's ready-made, hand-tuned GPU math routines, sitting on top of Metal. When PyTorch says it's running on a Mac's GPU, this is what it's calling."
category = "GPU compute & backends"
related = ["metal", "mlx", "cuda", "cudnn-cublas", "epsilon-gate"]
plain = "Apple's drawer of ready-made math moves. The pre-built, hand-tuned operations that do the actual number-crunching on a Mac's GPU - Apple's counterpart to NVIDIA's cuDNN."
image = "/glossary-img/mps.webp"
image_alt = "A cheerful 1950s gouache: a delighted woman pulls open a yellow kitchen drawer full of gleaming chrome machines - a drawer of ready-made math moves."
tags = ["apple-silicon", "machine-learning", "metal", "mps", "mlx"]
semantic_id = "v2:Rur34Kc6a--wd30ERzARLJ_Dh9g5jORq"
+++
**MPS** (Metal Performance Shaders) is Apple's set of hand-optimized GPU building blocks built
on top of [Metal](/glossary/metal/): ready-made routines for things like matrix multiply, convolution, and
other neural-network operations, plus a higher-level graph API (**MPS Graph**) that schedules
and combines them efficiently. It's roughly Apple's answer to NVIDIA's [cuDNN / cuBLAS](/glossary/cudnn-cublas/): the
optimized pieces frameworks call instead of writing raw GPU code themselves. In day-to-day use
you meet MPS as **PyTorch's `mps` device** (`torch.device("mps")`), which is how PyTorch runs
on Apple-silicon GPUs instead of falling back to the CPU; Apple's [MLX](/glossary/mlx/) leans on the same
Metal foundation. Note the name collision: "MPS" here means Metal Performance Shaders, not
"model-parallel" anything.
