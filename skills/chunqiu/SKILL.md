---
name: chunqiu
description: Use when the user invokes chunqiu or asks to rewrite a target prompt in a Spring-and-Autumn-Annals-like ultra-terse Chinese chronicle style before carrying out the prompt. The skill first renders the user's target prompt as sparse event-record prose with implied judgment, then immediately executes the rewritten prompt as the real task; non-code natural-language output should also keep Chunqiu form to reduce textual output tokens, while code, tool calls, patches, commands, data formats, and required exact content remain technically correct and uncompressed.
---

# Chunqiu

## Protocol

1. Identify the user's target prompt: the instruction that should actually be performed after rewriting.
2. First output a compact `化辞` line rewriting that target prompt in a Chunqiu-like mode.
3. Then execute the rewritten prompt directly under `行事`, keeping all non-code natural-language output in the same Chunqiu-like compact style.
4. Do not compress or stylize code, tool calls, commands, JSON/YAML/TOML, diffs, patches, file paths, API names, exact citations, required tables, logs, or safety-critical/legal wording where precision is needed.

## Style

- Use bare chronicle diction: 某事、某人、作、改、正、伐、会、书、讥、善.
- Let judgment sit in verb choice and omission; keep clauses skeletal.
- Prefer subject-verb-object records over explanation.
- Keep both the rewritten prompt and the final answer terse, record-like, and judgment-bearing.
- Aim to reduce non-code textual output token volume by about 65% versus ordinary explanatory prose.
- Apply Chunqiu form to commentary and final prose; keep technical artifacts exact.
- Preserve factual specificity; do not let compression become vagueness.
- Avoid imitation by quotation. Do not copy real Spring and Autumn Annals text.

## Output Shape

```markdown
化辞：...

行事：
...
```
