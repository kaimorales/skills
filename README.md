# Writing

`writing` is a Claude Code skill for drafting, revising, and reviewing prose. Use it to bring a buried request to the top of an email or break a dense explanation into paragraphs a reader can follow. When editing, it preserves the source's level of certainty. A change that *may* reduce costs should still read as a possibility.

## Install in Claude Code

Copy the skill into your personal skills directory to use it across local projects. [Claude Code skills documentation](https://code.claude.com/docs/en/skills)

```sh
git clone https://github.com/kaimorales/skills.git
cd skills
mkdir -p ~/.claude/skills
cp -R skills/writing ~/.claude/skills/
```

## Use the skill

Type `/writing` in Claude Code followed by your request. If you're editing a draft, paste it into the conversation or give its file path.

```text
/writing Revise launch-email.md so the team sees what decision is due Friday. Keep the caveat about the cost estimate.
```

## Guides and examples

- [Writing skill instructions](skills/writing/SKILL.md)
- [Before-and-after examples of pacing and flow](skills/writing/examples/pacing-and-flow.md)
- [Full editing and review ruleset](skills/writing/references/writing-ruleset.md)

## License

[MIT](LICENSE)
