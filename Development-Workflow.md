# Development Workflow

Forge follows a strict **Gitflow-lite** workflow, optimized for human-AI collaboration.

## Branching Strategy

- **`main`**: Production-ready code. Releases only.
- **`develop`**: Integration branch for the next release. **All work merges here.**
- **Temporary Branches** (Local Only): `feat/`, `fix/`, `docs/`, `chore/`. These should be deleted after merging into `develop`.

## Agentic Collaboration Cycle

1.  **Discovery & Audit**: Read `AI_DIRECTIVES.md` and `docs/AI_INSIGHTS.md` before starting.
2.  **Implementation Plan**: Propose changes via `implementation_plan.md` and get human approval.
3.  **Feature Branch**: Create a local feature branch from `develop`.
4.  **Verification**: Run `./scripts/run_tests.sh` to ensure all tests pass.
5.  **Merge & Push**: Merge into `develop` and push `develop` to origin.

## Quality Standards

- **Unit Tests**: Mandatory for all logic changes in `tests/`.
- **Type Hints**: Mandatory for all function signatures.
- **Docstrings**: Google-style documentation required for public modules.
- **Conventional Commits**: Use `feat:`, `fix:`, `docs:`, or `chore:` prefixes.
