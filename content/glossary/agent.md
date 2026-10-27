+++
title = "Agent"
summary = "A model that doesn't just answer but acts: it can run tools, search, write files, and take step after step toward a goal, deciding what to do next on its own."
category = "The big picture"
related = ["llm", "rag", "system-prompt", "context-window", "hallucination", "alignment"]
plain = "The difference between a cookbook and a cook. A chatbot tells you how to make dinner; an agent goes into the kitchen, opens the fridge, notices you're out of eggs, and orders more. Useful, and also a reason to keep an eye on the kitchen."
image = "/glossary-img/agent.webp"
image_alt = "An isometric cutaway: a boxy little robot alone in a kitchen, one hand on the open fridge, the other at the stove, an egg carton waiting on the floor."
tags = ["tooling", "alignment", "ai-safety"]
mentions = ["agent", "agents", "agentic"]
semantic_id = "v2:7rYH5GeI5oSMRWQyA8179fKN6aNtecif"
+++
An **agent** is an [LLM](/glossary/llm/) wired up to tools and put in a loop. Instead of producing one
answer and stopping, it can decide to search the web, read a file, run some code, or call another
program, look at the result, and decide what to do next. It keeps going until it thinks the job is
done, or something stops it.

The model itself hasn't changed; what changed is the plumbing around it. Each tool result gets fed
back into its [context window](/glossary/context-window/), and the model writes its next move as if
continuing a log of its own work. Coding assistants that edit a whole project, research tools that
read dozens of pages, and browser bots that click through websites are all agents.

Agents are powerful for the same reason they're risky. A chatbot that
[hallucinates](/glossary/hallucination/) gives you a wrong sentence; an agent that hallucinates can
take a wrong action, and then build the next ten steps on top of it. That's why so much
[alignment](/glossary/alignment/) work has shifted from 'what will it say' to 'what will it do.'
