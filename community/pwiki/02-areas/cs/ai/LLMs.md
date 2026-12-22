---
aliases:
  - LLM
mirror_remote: pwiki
mirror_path: 02-areas/cs/ai/LLMs.md
mirror_branch: master
mirror_commit: 295770340ba27226e1d2dfeeb06312faf1873323
mirror_blob: 9f1dba30289b6029a7f9de7c884de47daac1ff65
mirror_date: 2026-12-11T13:30:07+02:00
---
#ai #machinelearning 


A **large language model (LLM)** is a deep learning system trained on massive amounts of text to recognize patterns in language and generate human-like responses.

Core Mechanics

- **Tokenization:** Text is broken down into small chunks called tokens (words, subwords, or characters) and converted into numerical representations (embeddings).
- **Transformer Architecture:** Uses a "self-attention" mechanism to weigh the importance of different words relative to each other, allowing it to track context across long passages.
- **Next-Token Prediction:** During pre-training, the model learns grammar, facts, and reasoning patterns simply by predicting the most probable next token in a sequence.
- **Alignment & Tuning:** Post-training methods—like supervised fine-tuning (SFT) and reinforcement learning from human feedback (RLHF)—teach the raw model to follow instructions safely and helpfully.

Key Capabilities & Limits

- **Strengths:** Drafting and editing text, summarizing complex documents, translating languages, writing/debugging code, and acting as the reasoning engine for autonomous agents.
- **Limitations:** Because they predict probable text rather than querying a verified database, LLMs can "hallucinate" (invent plausible-sounding false information) and rely on external tools (like web search or code execution) for real-time data or exact math.


## links
[Machine Learning](Machine%20Learning.md)
[ML Transformers](ML%20Transformers.md)
[GPT](GPT.md)

[Dev with AI](../../../../../wiki/Computer-Science/AI/Dev%20with%20AI.md)


## future
Can old fashioned symbolic reasoning models on top of neural networks be useful? Possible

## weaknesses
Algebra
Common sense
Forgetting


## common sense
Background knowledge
Acquired
Some of it as symbolic nature. Not all
@owner there

Yesterday I cooked using a skillet at 500 degrees Celsius. Can I pick up the skillet?


## public llms
- https://ethz.ch/en/news-and-events/eth-news/news/2025/07/a-language-model-built-for-the-public-good.html