# Architecture

**Forge v2** uses a **profile-driven pipeline** architecture. Profiles define what gets generated; the pipeline orchestrates how it happens.

## Core Pipeline

The application logic lives in `src/forge/` and follows a clear stage-based flow:

```
Profile (TOML) → Loader → Renderer (Jinja2) → Applier → Disk
```

### Modules

| Module | Purpose |
| :--- | :--- |
| `cli.py` | Typer-based CLI entry point. Commands: `new`, `update`, `info`, `profiles`, `workspace`. |
| `pipeline.py` | Orchestrates the full flow: load profile → merge inheritance → render → apply → write lock. |
| `profile_loader.py` | Reads TOML configs (`profile.toml` + `structure.toml`) from `profiles/`. Resolves inheritance chains (child → parent → base). |
| `renderer.py` | Pure Jinja2 template rendering — no I/O. Returns `RenderedFile` objects in memory. Template lookup walks `template_dirs` child-first for inheritance. |
| `applier.py` | Writes rendered files to disk with strategies: CREATE, UPDATE, FORCE. Respects lock file state for safe updates. |
| `models.py` | Pydantic data models for profiles, rendered files, lock entries, and workspace config. |
| `wizard.py` | Interactive prompts for profile variables (project name, author, license, etc.). |
| `workspace_wizard.py` | Interactive prompts for workspace configuration. |
| `workspace.py` | Multi-project workspace scaffolding and management. |
| `lockfile.py` | `.forge.lock` tracks managed files with content hashes for safe updates. |
| `config.py` | Global configuration management (persisted in platform-appropriate config directory). |

### Pipeline Flow

```
1. CLI parses arguments (target dir, profile, flags)
2. Profile Loader reads TOML config and resolves inheritance
3. Wizard prompts for any unset variables (interactive mode)
4. Renderer applies Jinja2 templates with resolved variables
5. Applier writes files to disk (respecting lock state)
6. Lock file updated with content hashes
```

## Profile System

Profiles live in `profiles/` as TOML configs paired with Jinja2 templates:

```text
profiles/
├── base/
│   ├── profile.toml        # Base profile config
│   ├── structure.toml       # Directory/file structure
│   └── templates/           # Jinja2 templates
├── fullstack/
│   ├── profile.toml        # Inherits from base
│   ├── structure.toml
│   └── templates/
├── web/
│   └── ...
└── system/
    └── ...
```

Profiles support **inheritance**: a child profile merges with its parent, overriding only what it needs. Template lookup walks child-first, falling back to parent templates.

## The "AI-Native" Structure

When Forge runs, it produces a directory structure designed to help AI agents understand the project context immediately.

### Key Generated Files

*   **`CONTEXT.md`**: High-level project description, goals, and architecture. AI agents read this first to "ground" themselves.
*   **`AI_DIRECTIVES.md`**: Operational directives and coding standards for AI agents.
*   **`rules/ai_behavior.md`**: Behavioral guardrails (e.g., "Always run tests", "No shadow logic").
*   **`CLAUDE.md`**: Project context file for Claude Code.

### Generated Directory Layout

```text
.
├── CONTEXT.md              # AI context document
├── AI_DIRECTIVES.md        # AI operational directives
├── CLAUDE.md               # Claude Code project context
├── rules/
│   └── ai_behavior.md     # AI behavioral guardrails
├── docs/
│   └── feature_template.md # Standardized feature spec format
├── src/                    # Source code
├── tests/                  # Tests
└── ...
```

## Design Principles

1. **No Shadow Logic**: The pipeline reads structure from profiles — never hardcode file lists in the pipeline code.
2. **Discovery-Driven**: Reference projects (`reference_*/`) define the target state. If the template differs from the reference, the template is wrong.
3. **Separation of Concerns**: Loader loads, renderer renders, applier writes. No stage does another's job.
4. **Safe by Default**: Lock files prevent overwriting custom work during updates.
