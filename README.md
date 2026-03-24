# Skills

A collection of Claude Code skills by [@hidumou](https://github.com/hidumou).

## Install

Install a single skill:

```bash
# Global (all projects)
cp -r ignore ~/.claude/skills/ignore

# Project-level
cp -r ignore .claude/skills/ignore
```

Or install all skills at once:

```bash
git clone git@github.com:hidumou/skills.git /tmp/hidumou-skills
cp -r /tmp/hidumou-skills/*/ ~/.claude/skills/
```

## Available Skills

### `/ignore` — Claudeignore Generator

Generate `.claudeignore` files from curated templates to optimize Claude Code's context window.

```bash
/ignore              # Interactive menu
/ignore node         # Quick mode
/ignore python,go    # Multiple templates
/ignore auto         # Auto-detect project type
```

Supports: Node.js, Python, Java, Rust, Go, Mobile, Monorepo, DevOps.

## License

MIT
