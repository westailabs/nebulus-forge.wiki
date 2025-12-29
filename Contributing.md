# Contributing

We love contributions! **Forge** is an open-source project, and we welcome helps to improve its templates, logic, or documentation.

## Getting Started

1.  **Fork** the repository on GitHub.
2.  **Clone** your fork locally.
    ```bash
    git clone https://github.com/YOUR_USERNAME/The-AI-Native-Project-Scaffolder.git
    cd The-AI-Native-Project-Scaffolder
    ```
3.  **Install dependencies**:
    ```bash
    pip install -r requirements.txt
    pip install -r requirements-dev.txt
    ```
4.  **Install pre-commit hooks** (if available):
    ```bash
    pre-commit install
    ```

## Development Workflow

We follow a strict feature workflow to ensure quality.

### 1. Create a Branch
Always work on a new branch for each feature or fix.
```bash
git checkout -b feat/my-awesome-feature
```

### 2. Implement Changes
*   **Code**: Write clean, correctly type-hinted Python code in `src/`.
*   **Templates**: If modifying templates, check `src/project_generator/templates/`.
*   **Docs**: Update documentation in `docs/` or `README.md` if necessary.

### 3. Verify
Before committing, ensure all tests pass.
```bash
./scripts/run_tests.sh
```
This script runs `pytest`, `flake8`, and other checks.

### 4. Submit a Pull Request
*   Push your branch to your fork.
*   Open a Pull Request against the `develop` branch of the main repository.
*   Describe your changes clearly.

## Standards

*   **Code Style**: Black & Flake8.
*   **Docstrings**: Google Style.
*   **Type Hints**: Required for all functions.

## Adding New Features
If you are adding a major new feature, please start by creating a feature definition in `docs/features/` using the `docs/feature_template.md`.
