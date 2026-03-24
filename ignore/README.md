# /ignore — Claudeignore Generator

Generate `.claudeignore` files from curated templates to optimize Claude Code's context window. No network required — all templates are inline.

## Usage

```bash
/ignore              # Interactive — choose from template menu
/ignore node         # Quick — generate directly
/ignore python,go    # Multiple templates, comma-separated
/ignore auto         # Auto-detect project type
```

## Supported Templates

| ID | Description |
|----|------------|
| `node` | Node.js / Frontend (React, Vue, Next.js, Nuxt, Vite) |
| `python` | Python (Django, Flask, FastAPI, venv, pip, poetry) |
| `java` | Java / Kotlin (Spring Boot, Maven, Gradle) |
| `rust` | Rust (Cargo projects) |
| `go` | Go (Go modules, vendor) |
| `mobile` | Mobile (React Native, Flutter, iOS, Android) |
| `monorepo` | Monorepo / Full-stack (Turborepo, Nx, multi-language) |
| `devops` | DevOps / Infrastructure (Docker, Terraform, K8s) |

## Features

- **Quick mode** — pass template ID(s) as argument, instantly generate
- **Interactive mode** — no arguments, pick from a numbered menu
- **Auto-detect** — scans project root for signature files (`package.json`, `Cargo.toml`, etc.) and suggests matching templates
- **Merge** — multiple templates are deduplicated and combined with section headers
- **Safe** — if `.claudeignore` already exists, asks whether to append, overwrite, or cancel
