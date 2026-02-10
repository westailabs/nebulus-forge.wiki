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
*   **Fix**: Run `pipx ensurepath` and restart your terminal.

### Permission Denied (GitOps)
If Forge fails to initialize git, check your permissions for the target directory.
*   **Fix**: Ensure you have write access to the folder where you are creating the project.

### Environment "Bad Interpreter" / Path Errors
If you rename or move your project directory, Python will fail with `bad interpreter: no such file or directory` because virtual environments contain hardcoded paths.

**Fix**: Recreate the environment.
```bash
rm -rf venv
python3 -m venv venv
source venv/bin/activate
pip install -e .
```

### Lock File Conflicts
If Forge reports lock file conflicts during `--update`, it means a managed file was modified outside of Forge.

**Fix**: Either:
- Delete `.forge.lock` and re-run the update (will regenerate all managed files)
- Manually resolve by reviewing the lock file entries

## Support
If you encounter a bug not listed here, please [open an issue](https://github.com/jlwestsr/nebulus-forge/issues) on GitHub. Provide as much detail as possible, including your OS, Python version, and the exact command you ran.
