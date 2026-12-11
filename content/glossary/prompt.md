+++
title = "Prompt"
summary = "Whatever you type to a model. It's the model's whole view of the situation: it can't see your intentions, only the words, so the words do all the work."
category = "Talking to a model"
related = ["system-prompt", "token", "context-window", "temperature", "llm", "rag"]
plain = "A note slipped under a door to someone who has never met you. Whatever isn't on the note, they don't know. Who you are, what you meant, what you already tried: if it's not written down, it doesn't exist."
image = "/glossary-img/prompt.webp"
image_alt = "A gag cartoon: a hand slips a folded note through a door while, on the far side, a puzzled man in pajamas leans in with a magnifying glass, trying to work out who sent it."
tags = ["prompt-engineering", "token", "gpt"]
semantic_id = "v2:5mnnzK8V9Ja4S3BAQ7S9vffhb8l5LOyf"
+++
A **prompt** is the input you give a model: a question, an instruction, a document to summarize, an
image to describe. For an [LLM](/glossary/llm/), the prompt is simply the start of the text it will
continue, so its answer is shaped by everything in it: the wording, the examples, the tone, even
the typos.

That's why "prompt engineering" became a phrase. Asking for "a summary" and asking for "three
bullet points a busy manager could read in ten seconds" get very different results from the same
model. It's less a dark art than ordinary clear writing, aimed at a reader with no context at all.

In a chat app, what you type is only part of the real prompt. Behind it sit the
[system prompt](/glossary/system-prompt/), the whole conversation so far, and sometimes retrieved
documents ([RAG](/glossary/rag/)), all packed into the [context window](/glossary/context-window/)
together.
