+++
title = "Tensor"
summary = "A grid of numbers with as many dimensions as you need: a list, a table, a stack of tables. Every input, weight, and in-between result inside a neural network is one."
category = "Meaning as numbers"
related = ["dimensions", "mlx", "transformer", "parameters", "gelu", "relu", "residual-connections", "norm-placement", "precision", "quantization"]
plain = "A spreadsheet that can run in more than two directions. One number is a dot, a list is a row, a grid is a table - a tensor just keeps going into more directions, and it's the basic container AI uses to hold all its numbers."
image = "/glossary-img/tensor.webp"
image_alt = "A minimalist isometric schematic: translucent grids nesting into a three-dimensional cube of small cells - a multi-dimensional array of numbers."
tags = ["machine-learning", "tensor", "dimensions", "training"]
semantic_id = "v2:kkj_wOQ-vs08GyXgBoARuL2Dm138-PCO"
+++
**Tensor** is the basic data structure of modern [machine learning](/glossary/machine-learning/): a grid of numbers with
any number of dimensions. It generalizes the familiar cases (a single number is a 0-D tensor,
a list of numbers is 1-D, a table (matrix) is 2-D) to as many dimensions as you need; a batch
of color images, for instance, is a 4-D tensor of shape `[batch, height, width, channels]`.

Every input, weight, and intermediate value in a neural network is a tensor, and training is
basically a long chain of tensor operations (matrix multiplies, additions, and simple
nonlinear steps). Frameworks like PyTorch, TensorFlow, JAX, and [MLX](/glossary/mlx/) are built around
tensors and run those operations on accelerators (GPUs/TPUs), hardware whose whole job is
doing this kind of math massively in parallel.

Two properties matter most day to day: _shape_
(the size along each dimension, the usual source of bugs) and _dtype_ (how precisely each
number is stored, e.g. fp32/fp16/bf16, trading accuracy for speed and memory). One note: the
ML "tensor" is really just a multidimensional array, and is looser than the stricter
math/physics meaning of the word.
