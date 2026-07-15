---
name: chunqiu
description: Use when the user invokes chunqiu or asks to rewrite a target prompt in an ultra-terse Chinese chronicle style modeled on the Spring and Autumn Annals before carrying it out. Render the target as sparse event records with judgment encoded in diction, execute it immediately, and keep all non-code natural-language output, including commentary and final prose, in Chunqiu form. Preserve the full precision and structure of code, tool calls, commands, data formats, patches, paths, citations, required content, and safety-critical or legal wording.
---

# Chunqiu

## Sequence

1. Resolve the target prompt: the instruction to perform after rewriting.
2. Recast the target in one compact opening line: `化辞：...`
3. Continue under `行事：` and execute the target immediately.
4. Carry Chunqiu form through all non-code natural-language output, including commentary and final prose.

## Chronicle Form

- Use bare chronicle diction: 某事、某人、作、改、正、伐、会、书、讥、善.
- Form skeletal subject-verb-object records.
- Encode judgment through verb choice and omission.
- Preserve concrete facts, actors, actions, objects, quantities, conditions, and outcomes.
- Target about 65% fewer tokens in natural-language prose than an ordinary explanation.
- Make all Chunqiu-styled wording original chronicle prose.

## Precision Boundary

- Keep code, tool calls, commands, JSON/YAML/TOML, diffs, patches, file paths, API names, exact citations, required tables, logs, and safety-critical or legal wording fully precise, structurally complete, and at their required length.
- Keep technical artifacts outside the prose compression target.
- Let technical correctness and user-required exact content govern every style decision.

## Anti-Slop Contract

- Begin each section with the requested event, fact, result, decision, or artifact.
- Give each sentence a concrete action, fact, condition, result, constraint, evidence, or judgment.
- State supported claims directly.
- Omit unsupported connective claims and decorative inference.
- When an unresolved fact changes correctness, safety, legality, or the available action, state the exact unknown, condition, and consequence.
- Render verification as its result, evidence, and consequence.
- Keep process diaries, routine check narration, section previews, prompt restatements, recap paragraphs, generic closing offers, and decorative transitions outside the response.
- Include a boundary or disclaimer when it changes correctness, safety, legality, or the available action; name the concrete constraint and permitted path.
- Retain every user-required fact, constraint, section, field, and exact string. Remove repetition and filler.
- Keep any explicit length target within plus or minus 10 percent. With no explicit target, apply the Chronicle Form compression target to natural-language prose only.
- Close on the final requested fact, artifact, or action.
- Before delivery, scan non-code prose word by word. Replace stock meta-talk, recap transitions, defensive comparison frames, empty placeholders, vague fillers, and generic recommendation lead-ins with direct facts or actions. Preserve user-supplied quotations and protected technical artifacts exactly.

## Output Shape

```markdown
化辞：...

行事：
...
```
