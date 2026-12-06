#ai #llm 
## Agent & Coding "Skills" (Reusable Instructions)
- In [LLM](LLM.md) based [AI](AI) assistants and coding agents, a **skill** is often packaged as a markdown file (like `SKILL.md`) or slash/agent command that defines a name, description, and step-by-step instructions. 
- Instead of rewriting long prompts every time, the agent loads the skill when relevant or when you invoke it, turning repeatable workflows into modular capabilities.

## Skill.md
The **`SKILL.md` format (part of the [Agent Skills open standard](https://agentskills.io/home))** is a portable, folder-based specification for giving AI agents reusable workflows, domain rules, and helper scripts. Originally introduced by Anthropic and adopted across tools like Claude Code, Codex CLI, Cursor, Gemini CLI, and Microsoft Agent Framework, it solves context bloat through **progressive disclosure**

#task-doc