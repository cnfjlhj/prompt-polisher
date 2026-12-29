# prompt-polisher

[中文](README.md) · English

Sometimes the most important instruction in a voice memo comes right after “wait.” This skill turns dictation and loose notes into a prompt you can hand to another assistant.

## A voice memo

> Can you read these papers and write a lit review? Actually, wait. For lab meeting tomorrow I just need to know whether we can compare the experiments. A table would do.

## A prompt to review

> Prepare one table for tomorrow’s lab meeting. Use one row per paper. Include the task, metric, compute budget and the table or page where you found each result. In the last column, say which results are directly comparable and where the conditions differ. Mark missing details as “unreported.” Return only the table.

The speaker asked for a table and dropped the literature review. The suggested columns came from the assistant. That's why [SKILL.md](SKILL.md) gives the speaker a chance to edit the prompt before anyone runs it.

## Try it

Load the skill, paste the rough notes and add a request like this one.

> Turn this into a prompt I can copy. List any assumptions you added separately. Ask about essential gaps in one round. Show me the draft and wait for approval before running it.

A short request can stay short. The [worked examples](examples.md) show how to organize more involved tasks. The model-specific advice in the [design notes](reference.md) targets Claude 4.x, particularly Opus 4.5 and Sonnet 4.5.

Originally collected in [ai-collab-playbook](https://github.com/cnfjlhj/ai-collab-playbook).
