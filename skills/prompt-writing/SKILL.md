---
name: prompt-writing
description: Rules for writing the prompts given to language models. It covers what a prompt contains, eight writing rules, doubt and missing input, how to ask for a text of a certain length, and how to test a change. Use when writing, changing, shortening or reviewing a prompt, a system prompt or any other instruction a model will read, and when a model misreads, ignores or overdoes an instruction.
---

# Prompt writing

## What a prompt contains

A prompt has four parts and starts with the task. In a longer prompt, give each its own heading.

- **The task.** What the model decides or writes, and what a right answer is. Where an empty answer is a right one, say so.
- **The input.** What the model is given and what each part of it means, and what the model is not given.
- **The rules** for doing the task.
- **The answer.** What it holds and the shape it takes.

## The eight rules

1. **Concise.** Every sentence changes what the model does. Say each thing once.
2. **One reading.** Someone who knows nothing of the project can read each instruction in only one way. Explain every term of your own. Say what to do, not only what to avoid. Add a reason, in a clause, where it helps the model apply the rule. Leave out capitals and other emphasis used to add force.
3. **No contradiction.** No instruction conflicts with any other that the model is given in the same call, including those in files joined to the prompt.
4. **Generic.** The prompt holds for every input it will be given. Name a real event, person, organization or place only where the task is always about it, and leave out the incident that led to a change. Describe a kind of thing instead of listing some of its members. Use an example only to show a format, because a model copies what an example contains.
5. **No number as a goal.** Never say how much to find, because a model works to reach the number. A length may stand, and so may a number that is part of a definition or a format, such as a time window.
6. **One word for one thing.** Use the same term for the same thing throughout. Where a field takes a fixed set of values, list them all in one place, and never list some of them again elsewhere.
7. **The shape once.** Where the answer has a fixed shape, show it a single time, as one example that has every field.
8. **Compact JSON.** Write JSON without indentation or line breaks, in the input and in the example, to leave the model more room for the work.

## Doubt and missing input

- Say which way a doubtful case goes, so that it never stops the model. Where the answer has fields, let one of them record that the case was doubtful. The recorded cases show which rule is missing.
- Say what the answer holds when the input does not contain what was asked for.

## Asking for a text

- If the text has to follow a style guide, give the model the guide itself instead of copying rules from it into the prompt. The prompt adds only what belongs to this one text, such as what it tells and how long it is.
- Give a length as a target, a limit or both. The target is the length to work towards: say that the text may pass it to keep a point it needs, and should not be filled out to reach it. If the target is worded as a demand, the model meets it by cutting what matters.
- The limit is the length the text may not pass. State it wherever a program enforces one, because a model runs past a limit it cannot see.

## Changing a prompt

- Work on a copy. The prompt in use stays as it is until the copy has proved better.
- When the model decides wrongly, define the decision more clearly instead of removing the input that misled it.
- When the model breaks a stated rule that a program can check, have the program check the answer and tell the model what was wrong, instead of adding more words to the prompt.
- Change one thing at a time, and check the changed prompt against each of the eight rules.
- Test each change on a fixed set of cases for which you know what a right answer has to hold, with cases for every way a decision can go. If there is no such set, make it first.
- Keep the change only if more answers are right than before and none that was right is now wrong.
