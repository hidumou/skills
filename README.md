# Skills

A collection of [Claude Code](https://docs.anthropic.com/en/docs/claude-code) custom skills by [@hidumou](https://github.com/hidumou).

Skills are reusable prompt modules that extend Claude Code with specialized capabilities. Install them as slash commands and use directly in your workflow.

## Skills Directory

| Skill | Description |
|-------|------------|
| [`/ignore`](./ignore/) | Generate `.claudeignore` files from curated project-type templates |

## Install

### Install a single skill

```bash
# Global (all projects)
cp -r ignore ~/.claude/skills/ignore

# Project-level
cp -r ignore .claude/skills/ignore
```

### Install all skills

```bash
git clone git@github.com:hidumou/skills.git /tmp/hidumou-skills
cp -r /tmp/hidumou-skills/*/ ~/.claude/skills/
```

## License

MIT
