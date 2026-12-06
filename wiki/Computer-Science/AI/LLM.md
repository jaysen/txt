---
aliases:
  - LLMs
  - Large Language Models
  - LLM based AI
tags:
  - ai
  - llm
  - compsci
---
A **large language model (LLM)** is a deep learning system trained on massive amounts of text to recognize patterns in language and generate human-like responses.

## Core Mechanics

- **Tokenization:** Text is broken down into small chunks called tokens (words, subwords, or characters) and converted into numerical representations (embeddings).
- **Transformer Architecture:** Uses a "self-attention" mechanism to weigh the importance of different words relative to each other, allowing it to track context across long passages.
- **Next-Token Prediction:** During pre-training, the model learns grammar, facts, and reasoning patterns simply by predicting the most probable next token in a sequence.
- **Alignment & Tuning:** Post-training methods—like supervised fine-tuning (SFT) and reinforcement learning from human feedback (RLHF)—teach the raw model to follow instructions safely and helpfully.

## Key Capabilities & Limits

- **Strengths:** Drafting and editing text, summarizing complex documents, translating languages, writing/debugging code, and acting as the reasoning engine for autonomous agents.
- **Limitations:** Because they predict probable text rather than querying a verified database, LLMs can "hallucinate" (invent plausible-sounding false information) and rely on external tools (like web search or code execution) for real-time data or exact math.


