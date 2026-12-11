+++
title = "Embeddings"
summary = "Dense vectors where distance & direction encode meaning - the backbone of semantic search and RAG."
category = "Meaning as numbers"
related = ["latent-space", "dimensions", "tensor", "token", "context-window", "rag"]
plain = "Turning words into coordinates. Every word, sentence, or image gets pinned to a spot on a giant map where similar things land near each other - so 'king' sits close to 'queen,' and the computer can measure meaning with a ruler."
image = "/glossary-img/embeddings.webp"
image_alt = "A minimalist schematic: small glowing dots scattered across a dark field in loose clusters, faint lines between near neighbours - points placed so similar things sit close together."
tags = ["embeddings", "latent-space", "rag", "vector-search", "dimensions", "tensor"]
semantic_id = "v2:VeBjjmb5Qau0GRaBc7ATbK2jTdJyaFIv"
+++
**Embeddings** are a way of turning things (words, sentences, images, products, users) into
lists of numbers (vectors) arranged so that _distance and direction carry meaning_. The older
approach was to give each word an arbitrary ID, or a giant list that's all zeros except a
single 1 (a "one-hot" vector), which tells you nothing about how words relate.

An embedding
instead maps each word to a few hundred or few thousand real numbers (e.g. 768
[dimensions](/glossary/dimensions/)) where related items land near each other. They come out of training a model
and reading off one of its internal layers; the resulting vectors live in a [latent space](/glossary/latent-space/),
which is what makes the famous "king − man + woman ≈ queen" arithmetic work.

In practice
embeddings power semantic search, recommendations, clustering, and **RAG**
(retrieval-augmented generation: looking up relevant text to feed a model): you turn a query
into a vector and find the closest stored vectors. Those vectors are just [tensor](/glossary/tensor/)s, and at
scale they're kept in a **vector database** built for fast nearest-neighbor lookup.
