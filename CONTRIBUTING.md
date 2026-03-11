# Contributing

This repository is organized for team collaboration around preserved assignment materials. Follow these rules to keep the repo clean and predictable.

## Protected Originals

- Do not edit `notebooks/Assignment-Task-1-Moodle.ipynb` directly.
- Do not edit `notebooks/Assignment-Task-2-Moodle.ipynb` directly.
- If one of the original notebooks must change, open a dedicated pull request with `Notebook Content Change` in the title and explain why the change is necessary.

## Where New Work Goes

- Put new teammate experiments in a separate location such as `notebooks/team/` or another agreed folder.
- Do not overwrite or replace preserved originals.
- Keep repository organization files in place; update documentation when adding new folders.

## Branch Naming

Use descriptive branch names with the `codex/` prefix or another team-approved prefix.

Examples:

- `codex/docs-update`
- `codex/repo-setup`
- `codex/notebook-copy`
- `codex/team-experiment-alice`

## Commit Messages

Use clear prefixes:

- `docs:` for documentation-only changes
- `repo:` for repository structure changes
- `assets:` for reference material updates
- `chore:` for maintenance work

Avoid vague messages such as `update`, `fix`, or `123`.

## Pull Requests

Every pull request should state:

- whether the original notebooks were modified
- whether any large files were added
- whether teammates must manually add local data
- whether the change is documentation-only or structure-only

## Data And Outputs

- Do not commit datasets under `data/raw/`.
- Do not commit generated outputs under `outputs/`.
- Do not commit checkpoints, model weights, or archives.
- Review `git status` before every commit.

## Documentation Expectations

- Update both Chinese and English docs when changing collaboration rules or repository structure.
- Keep the root `README.md` concise and route long explanations to files under `docs/`.
