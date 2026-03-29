# Project Profiles

Forge uses a **profile-driven architecture** where each project archetype is defined in its own directory in `profiles/`.

## Available Profiles

| Profile | Purpose |
| :--- | :--- |
| **base** | Common foundations for all projects. Core context and standards. |
| **claude-governance** | For repositories managing AI governance rules and decision records. |
| **fullstack** | Production-grade Python web service with Docker and Ansible support. |
| **openclaw-agent** | Specialized structure for autonomous agents with Memory and SOUL. |
| **workspace** | Meta-orchestrator for multi-repository AI projects. |

## Using Profiles

When initializing a new project, you can specify the desired profile:

```bash
forge . --profile fullstack
```

Forge supports profile inheritance. If a profile is based on another, it will inherit all templates and configurations while allowing overrides.
