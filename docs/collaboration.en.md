# Collaboration Guide

## What Teammates Can Change

- Documentation under `docs/`
- Repository organization files such as `README.md`, `.gitignore`, and GitHub templates
- New teammate-owned notebooks or analysis files created outside the preserved originals

## What Teammates Should Not Change By Default

- `notebooks/Assignment-Task-1-Moodle.ipynb`
- `notebooks/Assignment-Task-2-Moodle.ipynb`
- Any local datasets under `data/raw/`

## Branch Workflow

Use feature branches instead of pushing directly to the default branch.

Recommended naming:

- `codex/docs-update`
- `codex/repo-setup`
- `codex/notebook-copy`
- `codex/team-experiment-<name>`

## Pull Request Rules

Every pull request should say:

- whether the original notebooks were modified
- whether new large files were introduced
- whether teammates must manually add missing data
- whether the change only affects structure or documentation

## Documentation-Only Changes

If a pull request only changes documentation, say so clearly in the PR title or description. Example: `docs: clarify dataset placement`.

## Keeping Data Out Of Git

- Never add real datasets to `data/raw/`
- Never add generated images or logs to `outputs/`
- Review `.gitignore` before introducing new local working folders
- Run `git status` before every commit

## Adding New Team Materials

If teammates want to add their own work, create new files or a dedicated folder such as `notebooks/team/`. Do not replace the preserved originals.
