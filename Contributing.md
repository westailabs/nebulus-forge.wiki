# Contributing

We love contributions! **Forge** is an open-source project, and we welcome help improving its profiles, templates, pipeline logic, or documentation.

## The Contribution Model

We follow the standard **Fork & Pull** workflow:

1.  **Fork** the repository to your own GitHub account.
2.  **Clone** your fork to your local machine.
3.  **Branch** off from `develop` for your specific feature or fix.
4.  **Push** your branch back to your fork.
5.  **Submit a Pull Request** (PR) from your fork to the main `nebulus-forge` repository.

> [!IMPORTANT]
> **Never commit directly to the upstream `main` or `develop` branches.** All changes must come through a Pull Request from your personal fork.

## Getting Started

1.  **Fork the repo**: Click the "Fork" button at the top right of the GitHub page.
2.  **Clone your fork**:
    ```bash
    git clone https://github.com/YOUR_USERNAME/nebulus-forge.git
    cd nebulus-forge
    ```
3.  **Set Upstream**:
    ```bash
    git remote add upstream https://github.com/jlwestsr/nebulus-forge.git
    ```
4.  **Install dependencies**:
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    pip install -e .
    ```
5.  **Install pre-commit hooks**:
    ```bash
    pre-commit install
    ```

## Development Workflow

### 1. Create a Branch
Always work on a new branch for each feature or fix.
```bash
# Ensure you are up to date
git checkout develop
git pull upstream develop

# Create your feature branch
git checkout -b feat/my-awesome-feature
```

### 2. Implement Changes
*   **Pipeline Code**: Core logic lives in `src/forge/` — modules include `pipeline.py`, `profile_loader.py`, `renderer.py`, `applier.py`, `models.py`, `wizard.py`, `workspace.py`, `lockfile.py`, `config.py`, and `cli.py`.
*   **Profiles & Templates**: Profile definitions live in `profiles/` (TOML configs + Jinja2 templates).
*   **Tests**: Write tests in `tests/` mirroring the `src/forge/` structure.
*   **Docs**: Update documentation in `docs/` or `README.md` if necessary.

### 3. Verify
Before committing, ensure all tests pass.
```bash
./scripts/run_tests.sh
```

### 4. Submit a Pull Request
1.  **Push** your branch to your fork:
    ```bash
    git push origin feat/my-awesome-feature
    ```
2.  **Open a Pull Request**: Go to the main repository on GitHub. You should see a prompt to open a PR from your branch.
3.  **Target**: Ensure your PR is merging into the `develop` branch.
4.  **Describe**: Clearly explain what your changes do.

## Standards

*   **Code Style**: Black (line-length 88) & Flake8.
*   **Docstrings**: Google Style.
*   **Type Hints**: Required for all functions.
*   **Conventional Commits**: Use `feat:`, `fix:`, `docs:`, `chore:` prefixes.

## Adding New Features
If you are adding a major new feature, please start by creating a feature definition in `docs/features/` using the `docs/feature_template.md`.
