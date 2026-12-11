+++
title = "Fine-tuning"
summary = "Taking a model that already knows a lot and training it a little more on your own examples, so it picks up a skill, a style, or a voice without starting from scratch."
category = "How models learn"
related = ["lora", "checkpoint", "parameters", "rlhf", "overfitting", "open-weights", "llm"]
plain = "Hiring an experienced chef and teaching them your restaurant's menu. You don't send them back to cooking school; you show them your dishes a few hundred times until they make them your way."
image = "/glossary-img/fine-tuning.webp"
image_alt = "A warm kitchen scene: an old chef in a toque leans in while a grandmother shows him how she folds her dumplings, a tray of them between their hands."
tags = ["fine-tuning", "training", "lora", "parameters"]
mentions = ["fine-tuning", "fine-tune", "fine-tuned"]
semantic_id = "v2:N-wN_Ko0xpO81qPxSjBfTaboWo8xOsWA"
+++
**Fine-tuning** is extra training on top of a model that's already been trained. The expensive part,
_pre-training_ on a mountain of general text, is done once by whoever built the model. Fine-tuning
takes that result (a [checkpoint](/glossary/checkpoint/)) and keeps training it on a much smaller,
focused set of examples: customer-support chats, legal documents, a particular writing voice, a
programming language.

Because the model already understands language, a few thousand good examples can change its
behavior a lot. That's also the danger: train too long on too little and it
[overfits](/glossary/overfitting/), memorizing your examples instead of learning from them, and
sometimes forgetting what it knew before.

Full fine-tuning adjusts every one of the model's [parameters](/glossary/parameters/), which needs
serious hardware. Most hobbyists use [LoRA](/glossary/lora/) instead, which trains a small add-on and
leaves the original alone. The chatbots you use were fine-tuned too, first on example conversations
and then with [RLHF](/glossary/rlhf/), which is what turns a raw text-predictor into an assistant.
