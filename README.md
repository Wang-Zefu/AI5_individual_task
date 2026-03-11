# Project Overview
## 项目概览

This repository is a collaboration-ready archive for the Moodle assignment materials downloaded on March 11, 2026. It preserves the two original notebooks without modifying their code, text, paths, outputs, or cell order, and adds bilingual documentation so teammates can understand how to use the repository safely.

本仓库是 2026 年 3 月 11 日下载的 Moodle 作业材料整理仓库，适合上传 GitHub 并供队友协作。仓库保留两份原始 notebook，不修改其中的代码、文本、路径、输出或 cell 顺序，同时补充中英文双语文档，帮助队友安全接手。

# Repository Structure
## 仓库结构

- `notebooks/`: original Moodle notebooks copied as-is
- `assets/figures/`: reference figures downloaded with the assignment materials
- `data/raw/`: local-only placeholders for datasets and style-transfer input images
- `outputs/`: local-only outputs generated when teammates run notebooks
- `docs/`: detailed bilingual documentation
- `.github/`: collaboration templates for issues and pull requests

- `notebooks/`：原始 Moodle notebook，原样复制
- `assets/figures/`：与作业一同下载的参考图片
- `data/raw/`：仅本地使用的数据集与风格迁移输入图占位目录
- `outputs/`：队友本地运行 notebook 后产生的输出目录
- `docs/`：详细的中英文双语文档
- `.github/`：Issue 与 Pull Request 协作模板

# Included Materials
## 已包含材料

- `Assignment-Task-1-Moodle.ipynb`
- `Assignment-Task-2-Moodle.ipynb`
- `figures/` reference images related to MRI classification and style-transfer examples
- Repository-level documentation for setup, collaboration, and provenance

- `Assignment-Task-1-Moodle.ipynb`
- `Assignment-Task-2-Moodle.ipynb`
- 与 MRI 分类和风格迁移示例相关的 `figures/` 参考图片
- 用于环境准备、协作和来源追踪的仓库级文档

# Missing Data
## 未包含数据

This repository does not include the large MRI dataset, the mini MRI dataset, custom style-transfer input images, trained weights, or generated outputs. Those materials should stay local and must not be committed to Git.

本仓库不包含 MRI 大数据集、mini MRI 数据集、自定义风格迁移输入图、训练权重或生成结果。这些材料应保留在本地，且不得提交到 Git。

# Collaboration Guide
## 协作入口

Use pull requests for all shared changes. By default, teammates must not directly edit the two original notebooks in `notebooks/`. If notebook content must change, create a dedicated pull request whose title includes `Notebook Content Change`.

所有共享修改都应通过 Pull Request 进行。默认情况下，队友不得直接编辑 `notebooks/` 下的两份原始 notebook。若必须修改 notebook 内容，请创建单独的 Pull Request，并在标题中包含 `Notebook Content Change`。

# Documentation Index
## 文档索引

- English project guide: [docs/README.en.md](docs/README.en.md)
- 中文项目说明: [docs/README.zh-CN.md](docs/README.zh-CN.md)
- English setup guide: [docs/setup.en.md](docs/setup.en.md)
- 中文环境与使用说明: [docs/setup.zh-CN.md](docs/setup.zh-CN.md)
- English collaboration guide: [docs/collaboration.en.md](docs/collaboration.en.md)
- 中文协作规范: [docs/collaboration.zh-CN.md](docs/collaboration.zh-CN.md)
- English source notes: [docs/source-notes.en.md](docs/source-notes.en.md)
- 中文来源记录: [docs/source-notes.zh-CN.md](docs/source-notes.zh-CN.md)
- Contribution policy: [CONTRIBUTING.md](CONTRIBUTING.md)

Keep this repository focused on organization and collaboration. If the team later decides to add cleaned notebooks, derived code, or reproducible training pipelines, do so in new files or folders rather than replacing the preserved originals.

请将本仓库保持为“整理与协作中心”。如果团队后续决定补充清理后的 notebook、派生代码或可复现实验流程，请使用新文件或新目录，不要覆盖保留的原件。
