# Project Guide

## Background

This repository packages Moodle assignment materials into a GitHub-friendly structure for teamwork. The goal is to preserve the original notebooks and related reference figures while adding enough repository-level documentation for teammates to collaborate safely.

## What Is Included

- `notebooks/Assignment-Task-1-Moodle.ipynb`: original notebook for MRI brain tumor classification
- `notebooks/Assignment-Task-2-Moodle.ipynb`: original notebook for neural style transfer
- `assets/figures/`: downloaded reference figures used in the assignment description
- `docs/`: bilingual project, setup, collaboration, and provenance notes

## What Is Not Included

- The large MRI training and validation dataset
- The mini MRI dataset mentioned for Task 1B
- Custom content and style images for style transfer
- Trained models, generated images, logs, or checkpoints

These items are intentionally excluded because they are local working assets rather than shareable repository source materials.

## Directory Guide

- `notebooks/`: preserved originals only
- `assets/figures/`: reference figures bundled with the assignment materials
- `data/raw/mri_big/`: local placeholder for the full MRI dataset
- `data/raw/mri_mini/`: local placeholder for the mini MRI dataset
- `data/raw/style_inputs/content/`: local placeholder for content images
- `data/raw/style_inputs/style/`: local placeholder for style images
- `outputs/`: local-only execution results

## GitHub Boundary

This repository is suitable for GitHub because it tracks materials that are lightweight, documented, and safe to share. It intentionally does not track raw datasets or generated artifacts. Before pushing changes, confirm that `git status` does not include anything under `data/raw/` or `outputs/`.

## How To Extend Safely

If the team later needs cleaned notebooks, reports, or implementation code, add them in new files or new directories. Keep the original notebooks intact so the team can always refer back to the exact downloaded source materials.
