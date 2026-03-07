# prompt-polisher

[中文](README.md) | English

This is a standalone prompt-refinement repo spun out from [`ai-collab-playbook`](https://github.com/cnfjlhj/ai-collab-playbook), focused on one thing:
**turn messy input—voice transcripts, stream-of-consciousness notes, and rough task descriptions—into a more executable structured prompt.**

It is not a universal prompt generator. It is most useful when the source input is genuinely messy and needs cleanup, intent extraction, and gap-filling before execution.

## Repository Contents

- [`SKILL.md`](SKILL.md): the main workflow
- [`reference.md`](reference.md): Anthropic / Claude 4.x prompt-engineering notes
- [`examples.md`](examples.md): example transformations from messy input to polished prompt

## When to Use It

- The raw input comes from voice transcription or informal dictation
- The request includes filler words, self-corrections, and missing details
- You want to refine the prompt before handing the task to a model

## Suggested Reading Order

1. Start with [`SKILL.md`](SKILL.md)
2. Then read [`examples.md`](examples.md)
3. Use [`reference.md`](reference.md) to understand the design choices behind the workflow

## Notes

- The workflow is currently shaped most strongly around Claude 4.x / Opus 4.5 / Sonnet 4.5 usage
- Good prompts still depend on clear goals and boundaries
- Preview-and-approval is part of the workflow, not an optional extra

## Origin

- Main repo: <https://github.com/cnfjlhj/ai-collab-playbook>
