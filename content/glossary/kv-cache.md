+++
title = "KV cache"
summary = "The model's scratch notes from earlier in the conversation, kept so it doesn't have to re-read everything from the start for every new word. It makes answers fast and eats a lot of memory."
category = "Local inference & formats"
related = ["attention", "context-window", "inference", "token", "quantization", "transformer"]
plain = "Keeping a bookmark and sticky notes instead of rereading the whole novel every time you turn a page. Much faster, but the notes pile up, and a very long book ends up with a very fat stack of them."
image = "/glossary-img/kv-cache.webp"
image_alt = "A gouache picture-book scene: a boy reads in a yellow armchair beside a teetering tower of sticky notes that climbs all the way up to the lamp."
tags = ["inference", "local-inference", "attention", "transformer"]
mentions = ["KV cache", "key-value cache"]
semantic_id = "v2:9H9s5KdFYo4-T92h4gBffbXjz924bOrt"
+++
When an [LLM](/glossary/llm/) writes, it produces one [token](/glossary/token/) at a time, and each new
token needs to look back at every token before it through [attention](/glossary/attention/). Done
naively, that means re-processing the entire conversation for every single word. The **KV cache**
avoids this: as each token is processed, the model saves two small sets of numbers for it, the
_keys_ and _values_ that attention uses, and reuses them for every token that follows.

That makes [inference](/glossary/inference/) dramatically faster, and it's why the first word of a
reply can take a moment while the rest stream quickly: the model is filling the cache with your
prompt first.

The cost is memory. The cache grows with every token in the
[context window](/glossary/context-window/), so a long conversation can need gigabytes for the cache
alone, on top of the model itself. On a laptop, it's often the cache, not the model, that decides how
long a conversation can get. Local runners can [quantize](/glossary/quantization/) the cache to shrink
it.
