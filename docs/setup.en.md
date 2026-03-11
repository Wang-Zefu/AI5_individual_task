# Setup Guide

## Clone The Repository

```bash
git clone <your-github-repo-url>
cd moodle_assignment_bundle
```

## Recommended Environment

At minimum, teammates need a Python environment that can open Jupyter notebooks. A lightweight option is:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install notebook jupyterlab
```

If the team later wants to execute the notebooks fully, additional machine learning dependencies may be required based on the original notebook content.

## Minimal Steps To Open The Materials

```bash
jupyter lab
```

Then open the files under `notebooks/`.

## Where To Place Missing Data

- Full MRI dataset: `data/raw/mri_big/`
- Mini MRI dataset: `data/raw/mri_mini/`
- Content images for style transfer: `data/raw/style_inputs/content/`
- Style images for style transfer: `data/raw/style_inputs/style/`

Do not commit these local files.

## Output Location

If teammates run notebooks and generate outputs, place them under `outputs/` or another local-only folder and keep them out of Git.

## Important Note About Original Paths

The original notebooks were preserved without content edits. Because of that, some relative image paths may reflect the original download layout rather than this repository layout. This is expected in the current archive-focused version of the repository.

## FAQ

### Why are some datasets missing?

Because the repository is designed for safe GitHub sharing and collaboration, not for bundling large raw datasets.

### Why were the notebooks not cleaned up?

Preserving the originals is part of the repository design. Any cleaned or adapted version should be created as a new file instead of rewriting the preserved source notebooks.
