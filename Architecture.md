# Architecture

Forge uses a **profile-driven pipeline** designed for maximum flexibility and safe project updates. The core engine is decoupled from the specific project templates (profiles).

## Core Modules

- **Data Models** (`models.py`): Pydantic models for profiles, rendered files, lock entries, and workspace config. Data structures only.
- **Profile Loader** (`profile_loader.py`): Reads TOML configs (`profile.toml` + `structure.toml`) from `profiles/`. Resolves inheritance chains (child → parent → base).
- **Renderer** (`renderer.py`): Pure Jinja2 template rendering — **no I/O**. Returns `RenderedFile` objects in memory.
- **Applier** (`applier.py`): Writes rendered files to disk with strategies: CREATE, UPDATE, FORCE. Respects lock file state for safe updates.
- **Pipeline** (`pipeline.py`): Orchestrates the entire process: load profile → merge inheritance → render → apply → write lock.
- **Lock File** (`lockfile.py`): `.forge.lock` tracks managed files with content hashes to detect and prevent overwriting user changes.

## AI Collaboration Framework

Forge is "AI-Native", meaning it assumes an AI agent will be part of the engineering team. Every forged project includes mandatory context files:

- `AI_DIRECTIVES.md`: Operational guardrails and technical constraints.
- `CLAUDE.md`: Persona definition and project-specific instructions.
- `GEMINI.md`: Protocol for communicating with the Project Manager.
- `WORKFLOW.md`: Standardized Git and development processes.
