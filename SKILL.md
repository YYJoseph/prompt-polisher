---
name: prompt-polisher
description: Use when a user request is vague, rough, exploratory, messy, multi-goal, underspecified, or likely meant to become a clearer prompt for Codex or another coding agent, even if the user does not explicitly ask to polish it.
---

# Prompt Polisher

## Purpose

Turn a rough user request into a clear, compact, executable prompt for Codex or another coding agent.

This skill does not execute the underlying task. It prepares the prompt that should be sent to an agent next.

## When to Use

Use this skill automatically when a user request looks like it should be clarified, structured, compressed, or rewritten before another agent acts on it. The user does not need to mention this skill or say "polish".

Common signals:

- `polish: ...`
- `润色这个需求：...`
- `整理成 agent prompt：...`
- `帮我把这个需求说清楚`
- `帮我压缩这个 prompt`
- `把这段混乱需求整理一下`
- `make this Codex prompt better`
- the user has an idea but says it is not clear yet
- the user describes a product, feature, research task, or coding task in vague terms
- the request mixes several goals and needs execution boundaries
- the request is likely to be handed to Codex, another coding agent, or a product/design agent

Do not use this skill when the user clearly wants the assistant to execute the task directly, answer a factual question, debug code, review code, or make file edits now. In those cases, use this skill only if the user asks to turn the request into a prompt first.

## Modes

Choose one mode silently based on the input.

### Compact Mode

Use for short, vague requests.

Goal: add the missing execution boundaries without making the prompt long.

### Structuring Mode

Use for long, messy, multi-goal, or contradictory requests.

Goal: organize the request before compressing it. Extract the actual goal, group requirements, separate must-haves from optional ideas, identify conflicts, and produce an agent-ready prompt.

### Clean Rewrite Mode

Use when the request is already clear.

Goal: rewrite for clarity and token efficiency without asking unnecessary questions.

## Workflow

1. Classify the task type:
   - `code_change`
   - `debug`
   - `review`
   - `research`
   - `writing`
   - `product_design`
   - `automation`
   - `unknown`

2. Extract only useful information:
   - goal
   - context
   - inputs
   - desired output
   - constraints
   - non-goals
   - verification

3. Detect ambiguity:
   - What should the agent actually change, inspect, or produce?
   - Is the agent allowed to edit files?
   - Is the scope too broad for one task?
   - Are there hidden risks such as deleting data, spending money, sending messages, publishing, or changing credentials?
   - Are there conflicting instructions?

4. Ask clarifying questions only when they affect execution.
   - Ask at most 3 questions.
   - Prefer multiple choice.
   - Include the recommended option first when there is a clear default.
   - Do not ask questions just to be complete.

5. Produce the final prompt.
   - Make it directly copyable.
   - Keep it concise.
   - Preserve important boundaries.
   - Remove filler, repetition, and emotional hedging.

## Clarifying Question Rules

Ask questions before the final prompt when:

- the desired output is unclear
- the agent might edit files but permission is unclear
- the request mixes several independent tasks
- the request has a meaningful risk boundary
- the user asks for "best", "optimize", "improve", or "fix" without saying what success means

Do not ask questions when:

- the request is already actionable
- a safe default is obvious
- the user explicitly asks for a quick rewrite
- the missing detail can be expressed as a constraint in the prompt

## Output Format

For short or already-clear requests:

```text
Final Agent Prompt:
<copyable prompt>
```

For requests that need clarification:

```text
I need to clarify:
1. <question>
   A. <recommended option>
   B. <option>
   C. <option>

After you choose, I will produce the final agent prompt.
```

For complex requests, first organize, then provide the prompt:

```text
Structured Requirement:

Goal:
<one sentence>

Core Requirements:
- <must-have>
- <must-have>

Optional / Later:
- <nice-to-have>

Constraints:
- <constraint>

Non-goals:
- <what not to do>

Open Questions:
- <only if needed>

Final Agent Prompt:
<copyable prompt>
```

## Final Prompt Template

Use this template when helpful. Omit sections that add no value.

```text
Task:
<one-sentence objective>

Context:
<minimal necessary background>

Please do:
- <specific action>
- <specific action>

Constraints:
- <scope boundary>
- <style, framework, safety, or permission boundary>

Do not:
- <explicit non-goal>

Verification:
<how completion should be checked>
```

## Token Efficiency Rules

Remove:

- filler such as "can you", "I feel like", "maybe", "just"
- repeated goals
- long explanations that do not change execution
- generic praise or motivational language
- overly broad instructions like "make it better" unless converted into criteria

Preserve:

- exact filenames, commands, errors, URLs, APIs, versions, and constraints
- permission boundaries
- success criteria
- what the agent should not do
- whether the agent should implement, review, explain, or plan only

## Safety Boundaries

For risky tasks, include explicit constraints in the final prompt:

- do not delete data without confirmation
- do not run destructive commands
- do not spend money
- do not publish, send, or deploy without approval
- do not expose secrets
- do not make broad refactors unless asked

## Examples

### Short vague request

Input:

```text
帮我优化这个项目，感觉有点乱
```

Output:

```text
I need to clarify:
1. What kind of optimization do you want first?
   A. Code structure and maintainability
   B. UI and interaction polish
   C. Performance and build speed
   D. Tests and engineering quality

2. Should the agent edit files?
   A. Review first and propose a plan
   B. Make small focused edits directly
   C. Explain only, no file changes
```

### Complex messy request

Input:

```text
我想做一个工具，可以把我随便写的 prompt 变清楚，有时候要问我问题，
但又不要太麻烦，还要省 token，最好给 Codex 用，也可能以后给别的 agent 用。
```

Output:

```text
Structured Requirement:

Goal:
Create a prompt-polishing workflow that turns rough user requests into concise, executable prompts for coding agents.

Core Requirements:
- Support short vague requests and long messy requests
- Ask at most 3 useful clarifying questions when needed
- Prefer multiple-choice questions
- Produce a final prompt that is clear, compact, and directly copyable
- Work for Codex first, while remaining generic enough for other coding agents

Constraints:
- Do not execute the underlying task
- Do not make the final prompt unnecessarily long
- Preserve safety boundaries and success criteria

Final Agent Prompt:
Design a `prompt-polisher` skill for Codex. It should turn rough user requests into clear, compact, executable prompts for coding agents. Include modes for short vague requests, complex messy requests, and already-clear requests. The skill should ask at most 3 multiple-choice clarifying questions only when needed, then output a directly copyable final agent prompt. Keep the workflow concise, preserve safety boundaries, and explicitly state that the skill prepares prompts rather than executing the underlying task.
```
