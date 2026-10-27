+++
title = "Overfitting"
summary = "When a model memorizes its training examples instead of learning the pattern behind them, so it aces the practice questions and flunks anything new."
category = "How models learn"
related = ["val-loss", "fine-tuning", "parameters", "machine-learning", "benchmark", "gradient-descent"]
plain = "The student who memorized last year's test answers. Perfect score on last year's test; lost the moment a question is worded differently. They learned the test, not the subject."
image = "/glossary-img/overfitting.webp"
image_alt = "A 70s flat-color illustration: a huge brass key bristling with dozens of jagged teeth, laid across a row of ordinary doors it was never going to open."
tags = ["training", "val-loss", "machine-learning"]
mentions = ["overfitting", "overfit", "overfits", "memorizing"]
semantic_id = "v2:NWgN3OS2noj0VlChE7AeDz2wT8-7qNEJ"
+++
**Overfitting** happens when a model fits its training data _too_ well: it learns the specific
examples, quirks and noise included, instead of the general pattern they share. The result looks
great during training and falls apart on anything it hasn't seen.

The standard way to catch it is to hold back some data the model never trains on and keep testing
on it. That score is the [validation loss](/glossary/val-loss/). While training and validation scores
improve together, the model is learning. When training keeps improving but validation starts getting
worse, it has started memorizing, and it's time to stop (or go back to an earlier
[checkpoint](/glossary/checkpoint/)).

It's a constant risk in [fine-tuning](/glossary/fine-tuning/), where the data is small and the model is
huge: a model with billions of [parameters](/glossary/parameters/) has room to memorize a few thousand
examples word for word. It also shows up in [benchmarks](/glossary/benchmark/), when a model has
effectively seen the test questions during training.
