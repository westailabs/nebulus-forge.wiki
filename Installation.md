# Installation

You can install **Forge** purely for usage, or set it up for local development.

## Prerequisites

*   **Linux** or **macOS** (Windows requires WSL2)
*   **Python 3.10+**
*   **pipx** (Recommended for usage) or **pip**

## Option 1: Global Installation (Recommended)

The easiest way to use Forge globally is with `pipx`. This installs it in an isolated environment and makes the `forge` command available everywhere.

```bash
# 1. Install pipx if you haven't already
# macOS: brew install pipx
# Linux: sudo apt install pipx
pipx ensurepath

# 2. Install Forge directly from GitHub
pipx install git+https://github.com/jlwestsr/nebulus-forge.git
```

**Verify installation:**
```bash
forge --help
```

## Option 2: Local Development Installation

Use this method if you want to contribute to the codebase or customize the profiles and templates.

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/jlwestsr/nebulus-forge.git
    cd nebulus-forge
    ```

2.  **Create a virtual environment:**
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```

3.  **Install in editable mode:**
    ```bash
    pip install -e .
    ```

4.  **Install pre-commit hooks:**
    ```bash
    pre-commit install
    ```

## Next Steps

Once installed, proceed to the **[[User Guide]]** to start scaffolding your first AI-native project.
