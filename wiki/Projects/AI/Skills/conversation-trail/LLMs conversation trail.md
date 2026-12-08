working on an [AI Skill](../../../../Computer-Science/AI/AI%20Skill.md) for the [LLMs conversation trail](LLMs%20conversation%20trail.md) idea


# Node format

## File name

`<trail> <short-topic> YYYY-MM-DD HHMM.md` — trail first, so nodes group by trail.

## Front matter

```yaml
---
trail: <trail name>
type: handoff
date: YYYY-MM-DD HH:MM
status: active | parked | done
previous: "[[<parent node file name>]]"   # empty for a root node
branched_from: "<parent section number>"  # e.g. 2.3; omit if not a branch
related: []
compression: C0 | C1 | C2
ste: false
source: transcript | context
---
```

## Sections (always numbered, always present — write "None" if empty)

```
# 1. Goal
# 2. Ideas and decisions
## 2.1 <idea>
## 2.2 <idea>
# 3. Open questions
## 3.1 <question>
# 4. Next step
```

- Number every idea and question so child nodes can branch from an exact point (e.g. `branched_from: 2.3`).
- One idea per subsection. Split compound ideas.
- Decisions state what was decided and, at C0/C1, why.

## STE

When `ste: true`, apply Simplified Technical English (ASD-STE100 style):

- Max 20 words per sentence (procedures), 25 (descriptions).
- Active voice. One idea per sentence.
- Use the simplest common word; one word = one meaning throughout the node.
- No idioms, no phrasal verbs where a single verb works.
