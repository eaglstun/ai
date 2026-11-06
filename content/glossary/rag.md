+++
title = "RAG"
summary = "Retrieval-augmented generation: before the model answers, look up relevant documents and paste them into the prompt, so it answers from the source instead of from memory."
category = "Talking to a model"
related = ["embeddings", "context-window", "hallucination", "latent-space", "agent", "prompt"]
plain = "An open-book exam. Instead of hoping the student memorized the right page, you hand them the textbook opened to it. They can still misread it, but they're no longer making things up from a fuzzy memory."
image = "/glossary-img/rag.webp"
image_alt = "A navy-and-vermilion illustration: a librarian brings an open reference book with a red bookmark to a writer seated at a typewriter, with bookshelves behind them."
tags = ["rag", "embeddings", "vector-search", "prompt-engineering"]
mentions = ["RAG", "retrieval-augmented", "retrieval"]
semantic_id = "v2:dPtvhKCUQIW3T52hQxApVbrDTdI5fYBl"
+++
**RAG** (retrieval-augmented generation) is a way of giving a model the facts it needs right when it
needs them. When a question comes in, a search step first finds the most relevant chunks of text
(your company's docs, a set of PDFs, a website) and pastes them into the model's
[context window](/glossary/context-window/) along with the question. The model then answers with the
source sitting right in front of it.

The search is usually done with [embeddings](/glossary/embeddings/): every chunk of text gets turned
into a list of numbers that captures its meaning, and the chunks whose numbers sit closest to the
question's get pulled in. That's how "how do I get a refund" can find a page titled "Returns policy"
without sharing a single word.

RAG is the most common fix for [hallucination](/glossary/hallucination/) and for models not knowing
anything newer than their training data. It doesn't cure either. If the search grabs the wrong page,
the model will confidently answer from the wrong page.
