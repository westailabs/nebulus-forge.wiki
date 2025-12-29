# User Guide

This guide covers how to use **Forge** to scaffold new projects, update existing ones, and configure your environment.

## Creating a New Project

The core function of Forge is to create a new AI-native project structure.

### Basic Usage

To scaffold a project in the current directory:
```bash
forge .
```

To scaffold in a specific directory:
```bash
forge ~/projects/my-new-agent
```

### Interactive Mode

By default, Forge might ask you questions. You can explicitly trigger the interactive wizard (if not already default) or pass flags to skip it.

```bash
forge . --interactive
```

## Updating an Existing Project

One of Forge's most powerful features is **Idempotent Updates**. This allows you to "re-forge" an existing project to get the latest standard files (like updated `rules/ai_behavior.md` or new CI/CD workflows) without overwriting your custom work.

```bash
cd ~/projects/my-existing-project
forge . --update
```

> [!NOTE]
> Forge uses a smart update logic. It will check for the existence of standard files. If they are missing, it adds them. If they exist but are "managed" files (like the `rules/` directory), it may prompt you or update them based on the configuration.

## Global Configuration

You can configure default behaviors for Forge using a standard config file located at `~/.forge.yaml`.

### Managing Configuration

View your current configuration (this feature may vary by version, check `forge --help`):
```bash
# Check help for specific config viewing commands
forge --help
```

Set a default value (e.g., default author name):
```bash
forge --config-set author_name="Jane Doe"
```

### Configuration Options

Common configuration keys include:
*   `author_name`: Your name, used in `pyproject.toml` and license files.
*   `default_license`: (e.g., "MIT")
*   `coc_email`: Email for the Code of Conduct.

## CLI Reference

| Flag | Description |
| :--- | :--- |
| `path` | (Positional) The target directory for the project. |
| `--update` | Update an existing project instead of creating a new one. |
| `--interactive` | Run the guided wizard. |
| `--config-set KEY=VALUE` | Update global configuration (e.g., author_name). |
| `--help` | Show the help message and exit. |
