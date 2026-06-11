# Prompt Polisher

Prompt Polisher is a Codex skill that turns rough, vague, or messy requests into clear, compact prompts for Codex or another coding agent.

It is designed for the moment before execution: when an idea is promising, but the boundaries, desired output, risks, or success criteria are not clear enough yet.

## What It Does

- Clarifies vague or exploratory requests
- Structures multi-goal or messy ideas
- Compresses long prompts without losing important constraints
- Asks at most 3 clarifying questions when execution would otherwise be ambiguous
- Produces a directly copyable final agent prompt
- Preserves safety boundaries such as not deleting data, spending money, publishing, or exposing secrets without approval

## When It Triggers

The skill is intended to trigger automatically when a user request is:

- vague, rough, or exploratory
- underspecified
- mixing multiple goals
- likely meant to become a prompt for Codex or another agent
- describing a product, feature, research task, or coding task that needs better execution boundaries

The user does not need to explicitly say "polish this prompt".

It should not trigger when the user clearly wants the assistant to directly answer a factual question, debug code, review code, or edit files immediately.

## Installation

Copy `SKILL.md` into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills/prompt-polisher
cp SKILL.md ~/.codex/skills/prompt-polisher/SKILL.md
```

Then restart or reload Codex so the skill metadata is discovered.

## Example

Input:

```text
I want to build a viral AI tool, but the product idea is not clear yet.
```

Output:

```text
I need to clarify:
1. What type of AI tool are you leaning toward?
   A. A high-frequency productivity tool
   B. A professional workflow tool
   C. A social or entertainment tool

2. What should the agent produce next?
   A. Product direction and MVP requirements
   B. A runnable web app prototype
   C. Market research and opportunity analysis

After you choose, I will produce the final agent prompt.
```

## Files

- `SKILL.md`: the Codex skill definition

## License

Add a license if you plan to publish or distribute this skill broadly.
