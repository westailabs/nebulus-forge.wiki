# Contributing

We love contributions! **Forge** is an open-source project, and we welcome helps to improve its templates, logic, or documentation.

## The Contribution Model

To ensure a smooth collaboration, we follow the standard **Fork & Pull** workflow:

1.  **Fork** the repository to your own GitHub account.
2.  **Clone** your fork to your local machine.
3.  **Branch** off from `develop` for your specific feature or fix.
4.  **Push** your branch back to your fork.
5.  **Submit a Pull Request** (PR) from your fork to the main `The-AI-Native-Project-Scaffolder` repository.

> [!IMPORTANT]
> **Never commit directly to the upstream `main` or `develop` branches.** All changes must come through a Pull Request from your personal fork.

## Getting Started

1.  **Fork the repo**: Click the "Fork" button at the top right of the GitHub page.
2.  **Clone your fork**:
    ```bash
    git clone https://github.com/YOUR_USERNAME/The-AI-Native-Project-Scaffolder.git
    cd The-AI-Native-Project-Scaffolder
    ```
3.  **Set Upstream**:
    ```bash
    git remote add upstream https://github.com/jlwestsr/The-AI-Native-Project-Scaffolder.git
    ```
4.  **Install dependencies**:
    ```bash
    pip install -r requirements.txt
    pip install -r requirements-dev.txt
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
*   **Code**: Write clean, correctly type-hinted Python code in `src/`.
*   **Templates**: If modifying templates, check `src/project_generator/templates/`.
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

*   **Code Style**: Black & Flake8.
*   **Docstrings**: Google Style.
*   **Type Hints**: Required for all functions.

## Adding New Features
If you are adding a major new feature, please start by creating a feature definition in `docs/features/` using the `docs/feature_template.md`.
