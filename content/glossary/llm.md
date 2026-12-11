+++
title = "LLM"
summary = "Large language model: a program trained on an enormous pile of text to predict the next word. ChatGPT, Claude, and Gemini are all LLMs wearing different outfits."
category = "The big picture"
related = ["gpt", "transformer", "token", "parameters", "hallucination", "open-weights", "inference", "fine-tuning", "prompt", "agent", "rlhf", "benchmark"]
plain = "A very, very well-read parrot with no memory of where it read anything. It has absorbed so much text that it can continue almost any sentence you start in a convincing way, which turns out to cover essays, code, jokes, and arguments."
image = "/glossary-img/llm.webp"
image_alt = "A 70s sci-fi paperback painting: a huge orange parrot perched atop a stepped pyramid of books, while a tiny astronaut stands at the base looking up at it."
tags = ["gpt", "transformer", "machine-learning", "parameters"]
mentions = ["LLM", "large language model"]
semantic_id = "v2:F2f2TKYThpK0AygBj0BTF7nBb9q0aMXM"
+++
An **LLM** (large language model) is a [machine learning](/glossary/machine-learning/) model trained on a huge
amount of text (books, websites, code, forum arguments) to do one thing: given some text, predict
the next [token](/glossary/token/). Do that billions of times during training and the model ends up
holding a compressed picture of how language, and a lot of the world described in language, tends
to go. Nearly all modern LLMs are [transformers](/glossary/transformer/), most of them in the
[GPT](/glossary/gpt/) style.

The "large" is about [parameters](/glossary/parameters/): the learned numbers inside, now counted in
billions. Size buys ability, but it also buys cost: more memory to run it, more electricity to train
it. ChatGPT, Claude, Gemini, Llama, and [Qwen](/glossary/qwen/) are all LLMs; the differences are in
training data, size, and the [fine-tuning](/glossary/fine-tuning/) that turns a raw text-predictor into
something that answers questions politely.

The thing worth keeping in your head: an LLM produces _plausible_ text, and plausible usually means
true, but not always. That gap is where [hallucination](/glossary/hallucination/) lives.
