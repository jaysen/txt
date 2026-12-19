---
aliases:
  - Dev with LLMs
  - Developing with AI
tags:
  - ai
  - dev
  - compsci
category:
  - CompSci
  - Tech
fork_remote: pwiki
fork_path: Dev with AI.md
fork_branch: master
fork_commit: 295770340ba27226e1d2dfeeb06312faf1873323
fork_blob: 7ad580adf4d29952ad5cfc015389b779bb38e08f
fork_date: 2026-12-14T12:29:26+02:00
---
Software dev with [LLMs](../../../community/pwiki/02-areas/cs/ai/LLMs.md)

## notes to the genie
- well chunked commits, then assess outcome after commit - consider redo/refactor with what you've learnt from implementing.
- after feature is done, review changes with respect to maintainability and readability. 


## notes on a process
- a disciplined, **iterative approach**  that involves oscillating between two distinct phases:
	*   **The Sprint (Feature Implementation):** Leveraging the "genie" (AI) to quickly build out new functionality or prototypes. During this phase, velocity is prioritised, even if the resulting code is imperfect
	*   **The Pause (Consolidation and Refactoring):** This is the critical step for maintainability. Once a feature is shipped, the human must intentionally step in to:
		*   **Refactor:** Eliminate duplication and improve code readability (24:45-25:02).
		*   **Strengthen Futures:** Proactively improve the design to maintain optionality, ensuring the system remains flexible for future changes rather than becoming a "locked-in" mess (24:35-25:35).
		*   **Verify Learning:** Use the pause as a moment to evaluate what was actually learned during the implementation, rather than just blindly pushing for the next output (32:13-33:15).
- **don't forget the learn stage**
	- not necessarily every feature - but a staged approach to it 
		- what should i learn from this?
		- i don't know this language, so what are the things i need to understand?

## see also
- [20261001 dev-ing with a genie - a Kent Beck talk](../../../blog/2026/20261001%20dev-ing%20with%20a%20genie%20-%20a%20Kent%20Beck%20talk.md)
- [Using Simplified Technical English with LLMs](Using%20Simplified%20Technical%20English%20with%20LLMs.md)

