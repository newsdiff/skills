# newsdiff.io skills

[newsdiff.io](https://newsdiff.io) compares how different outlets and countries report the same news event. It uses language models for that work, and the instructions it gives them are public in [newsdiff/prompts](https://github.com/newsdiff/prompts).

This repository contains the newsdiff.io writing rules as two *skills*. A skill is a folder with a Markdown file, `SKILL.md`. The file starts with a few lines that tell an AI agent when to use the skill, followed by the rules themselves. You can also read it yourself, like any other page.

| Skill | What it is for |
|---|---|
| [`house-style`](skills/house-style/SKILL.md) | Writing, editing or judging a news text or a title |
| [`prompt-writing`](skills/prompt-writing/SKILL.md) | Writing, changing or reviewing a prompt, the instructions given to a language model |

## Use the files directly

This method works with any agent that reads `SKILL.md` folders. It's also the one to use if you want to read the rules without an agent. Add this repository to your own as a Git submodule and check out a released version. Each release is a Git tag. Run these commands in a shell, from the root of your repository:

```sh
git submodule add https://github.com/newsdiff/skills.git skills
git -C skills checkout newsdiff-writing--v1.0.0
git add skills
```

Then point your agent at `skills/skills/`. The first `skills` is the submodule, and the second is the folder inside it that contains the two skills.

If you don't need a submodule, clone this repository and point your agent at the `skills/` folder in the clone.

## Install as a plugin

Some coding agents have a `/plugin` command, which installs skills from a *plugin marketplace*: a repository that lists plugins. This repository is a marketplace with one plugin, `newsdiff-writing`, which contains both skills. If your agent has this command, enter these two lines in the agent, not in a shell:

```
/plugin marketplace add newsdiff/skills
/plugin install newsdiff-writing@newsdiff
```

## License

This project is available under the [MIT license](LICENSE).
