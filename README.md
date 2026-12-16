# Python PyPi Package Template

Do you like building python packages? Do you hate configuring all of the things? This is for you.

Here's a video demonstrating how to create a package. It's pretty short and shows you how to walk through the whole process:

[![Extracting Project Tooling into a PyPi Package](https://img.youtube.com/vi/FaQrM-85DEk/0.jpg)](https://www.youtube.com/watch?v=FaQrM-85DEk)

Create a new folder with your package name (this makes it easier to infer the package name from the folder name via copier scripts):

```shell
mkdir your-project
cd your-project
```

Then run the copier script to set up the package:

```shell
uv tool run --with jinja2_shell_extension copier@latest copy --trust --vcs-ref=HEAD https://github.com/iloveitaly/python-package-template .
```

## What is Provided?

Here are the key tools and features provided:

1. **`mise` and `uv`**. `mise.toml` installs the current stable Python (3.15), plus uv, gitleaks, and just. Mise creates and activates the project virtualenv (`python.uv_venv_auto`). Shared environment variables live in `[env]` in `mise.toml`; machine-specific values go in gitignored `mise.local.toml` (`just setup` copies `mise.local.example.toml` into place). Generated packages still declare `requires-python = ">=3.13"` and CI tests 3.13 through 3.15.
2. **Justfile**. Provides commands for setting up (`just setup`) and cleaning (`just clean`) the project environment. CLI projects also include `just install_editable` to install the checkout globally and update existing mise installations.
3. **GitHub Actions.** Repo metadata sync, package build and publish.
4. **Dependabot.** Weekly updates for GitHub Actions, uv, and Docker Compose.
5. **VS Code Settings.** Ruff formatting/fix-on-save, ty language server configuration, and the ty and Ruff extension recommendations.
6. **ty.** Strict type checking in `ty.toml`, including the opt-in rules, and a `py.typed` marker so downstream checkers see the published types.
7. **CLI Script Hook.** Remove if you aren't publishing a package with a CLI.
8. **LLM IDE Rules.** Optional setup for better AI-assisted development with GitHub Copilot, Cursor, etc. `just setup` explodes `instructions.md` into IDE-specific rule files and refreshes ignore entries when that file is present.
9. **GitHub Configuration.** `just` recipes to configure your GitHub repo.
10. **Gitleaks.** Installed via mise and run as part of `just lint` to scan git history for secrets. `just gitleaks_baseline` writes `.gitleaksignore` from current findings.

## User Prompts

Prompt to take this template, combined with code extracted from a project, and create an open source project.

```
This repo:

1. Has a generic/empty template for a python package
2. Has a file extracted from a project @extract.py

Can you:

1. $INTEGRATE_CODE_INSTRUCTIONS
2. Add any `uv add` packages required for this to run
3. Make sure all tests pass. Add some basic tests.
4. Update the @README.md
5. Update the `pyproject.toml` keywords (maximum of 4) and description based on the contents of this repo. Do not use `.` in a keyword.
6. Make sure all linting issues are corrected by running `just lint`
```

## Template Prompts

```md
Inspect pyproject.toml.jinja and update the version minimums to the be the current values of the resolved packages.
```

## Trusted Publishers

This is setup to be used with PyPi trusted publishers. You can easily change this configuration by adding `--token ${{ secrets.PYPI_API_TOKEN }}` to the build workflows.

## Related

* https://github.com/superlinear-ai/substrate
