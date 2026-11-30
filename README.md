# Skill Shelf

A collection of reusable skills for AI agents, starting with a reverse dictionary that helps you find the right English word or phrase from a description.

## Skills

| Skill | What it does |
| --- | --- |
| [find-english-word](skills/find-english-word/README.md) | Turns a meaning or sentence fragment into a dictionary entry with pronunciation, usage, examples, and other ways to say the same thing. |

## Install

From the project where you want to use the skill, run:

```sh
npx skills add ranbims/skill-shelf --skill find-english-word
```

In a client that supports slash commands, try:

```text
/find-english-word the piece of paper a shop gives you to show you paid
```

The result is *receipt*. See the [full sample entry](skills/find-english-word/SKILL.md#examples).

## Adding a skill

Give each skill its own `skills/<name>/` folder with a `SKILL.md` whose `name` matches the folder. Add it to the table above. From the repository root, run `npx skills add . --list` to check discovery without installing anything.

[MIT license](LICENSE)
