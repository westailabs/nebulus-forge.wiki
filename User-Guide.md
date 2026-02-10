# User Guide

This guide covers how to use **Forge** to scaffold new projects, update existing ones, and configure your environment.

## Creating a New Project

### Basic Usage

To scaffold a project in the current directory:
```bash
forge .
```

To scaffold in a specific directory:
```bash
forge ~/projects/my-new-agent
```

### Choosing a Profile

Forge ships with multiple profiles for different project types:

```bash
# Use the fullstack profile (default)
forge my-project --profile fullstack

# Use the web profile
forge my-project --profile web

# Use the system profile
forge my-project --profile system
```

List available profiles:
```bash
forge profiles
```

### Choosing a Package Manager

```bash
# Use pip (default)
forge my-project --manager pip

# Use poetry
forge my-project --manager poetry

# Use uv
forge my-project --manager uv
```

### Interactive Mode

By default, Forge runs an interactive wizard that prompts for project variables (name, author, license, etc.). You can skip it by providing all values via flags.

## Updating an Existing Project

One of Forge's most powerful features is **Safe Updates**. This allows you to re-forge an existing project to get the latest standard files (like updated `rules/ai_behavior.md` or new CI/CD workflows) without overwriting your custom work.

```bash
forge . --update --profile fullstack
```

Forge uses a `.forge.lock` file to track managed files with content hashes. During updates:
- Missing standard files are added
- Managed files that haven't been customized are updated
- Files you've modified are left untouched

## Workspace Management

Forge can scaffold and manage multi-project workspaces:

```bash
forge workspace
```

## CLI Reference

| Command / Flag | Description |
| :--- | :--- |
| `forge [TARGET_DIR]` | Scaffold a new project (default: current directory) |
| `--update`, `-u` | Safe update: add missing files without overwriting custom work |
| `--profile` | Choose archetype: `fullstack` (default), `web`, or `system` |
| `--manager` | Choose package manager: `pip` (default), `poetry`, or `uv` |
| `--config-list` | Display global configuration settings |
| `--config-set KEY=VALUE` | Set global defaults (e.g., `--config-set author_name="Jane Doe"`) |
| `forge profiles` | List available profiles |
| `forge workspace` | Scaffold a workspace |
| `forge info` | Show project info |
| `--help` | Show the help message and exit |

## Global Configuration

You can configure default behaviors for Forge using the `--config-set` and `--config-list` commands:

```bash
# View current configuration
forge --config-list

# Set defaults
forge --config-set author_name="Jane Doe"
forge --config-set default_license="MIT"
```

Common configuration keys:
*   `author_name`: Your name, used in `pyproject.toml` and license files.
*   `default_license`: (e.g., "MIT")
*   `coc_email`: Email for the Code of Conduct.
