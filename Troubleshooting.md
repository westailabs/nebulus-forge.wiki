# Troubleshooting

Common issues and solutions for using **Forge**.

## Installation Issues

### `pipx: command not found`
Ensure `pipx` is installed and in your path.
*   **Fix**: Run `pipx ensurepath` and restart your terminal.

### Python Version Errors
Forge requires Python 3.10 or higher.
*   **Fix**: Check your version with `python3 --version`. If it is older, please upgrade Python.

## Usage Issues

### "command not found: forge"
This usually means the `pipx` bin directory is not in your PATH.
*   **Fix**: Run `pipx ensurepath`.

### Permission Denied (GitOps)
If Forge fails to initialize git, check your permissions for the target directory.
*   **Fix**: Ensure you have write access to the folder where you are creating the project.

## Support
If you encounter a bug not listed here, please [open an issue](https://github.com/jlwestsr/The-AI-Native-Project-Scaffolder/issues) on GitHub. provide as much detail as possible, including your OS, Python version, and the exact command you ran.
