# Architecture

**Forge** is built to be modular, extensible, and "AI-Native" from the ground up.

## Core Components

The application logic is separated into distinct modules within `src/project_generator/`:

*   **`cli.py`**: The entry point. Handles argument parsing (via `argparse` or `click`) and dispatching commands.
*   **`engine.py`**: The "brain" of the operation. It orchestrates the file generation process, manages template rendering, and handles file I/O.
*   **`wizard.py`**: Handles the interactive user interface (TUI), asking questions and gathering inputs when running in interactive mode.
*   **`config_manager.py`**: Manages global user configuration (persisted in `~/.forge.yaml`).
*   **`git_ops.py`**: Handles all Git-related operations, such as initializing repositories and creating initial branches (`main`, `develop`).

## The "AI-Native" Structure

When Forge runs, it produces a specific directory structure designed to help AI agents understand the project context immediately.

### Key Files

*   **`CONTEXT.md`**: A high-level description of the project, its goals, and architecture. AI agents read this first to "ground" themselves.
*   **`rules/ai_behavior.md`**: Operational guardrails. This file tells the AI *how* to behave (e.g., "Always run tests", "No shadow logic").
*   **`.aider.conf.yml`**: Configuration for Aider, ensuring it automatically loads the context and rules files.

### Directory Layout

```text
.
├── CONTEXT.md
├── rules/
│   └── ai_behavior.md
├── docs/
│   └── feature_template.md  # Standard unit of work
├── src/                     # Source code
├── tests/                   # Tests
└── ...
```

## Feature Workflow

Forge encourages a specific workflow for feature development, which is documented in the generated `docs/feature_template.md`. This standardizes how human-AI teams scope, build, and verify features.
