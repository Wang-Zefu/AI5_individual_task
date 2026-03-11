# 项目说明

## 项目背景

本仓库将 Moodle 作业材料整理为适合上传 GitHub 且便于团队协作的结构。核心目标是保留原始 notebook 和相关参考图片，同时补充足够的仓库级文档，使队友能够安全接手。

## 已包含内容

- `notebooks/Assignment-Task-1-Moodle.ipynb`：脑肿瘤 MRI 分类原始 notebook
- `notebooks/Assignment-Task-2-Moodle.ipynb`：神经风格迁移原始 notebook
- `assets/figures/`：题目说明中相关的参考图片
- `docs/`：项目说明、环境准备、协作规范、来源记录等双语文档

## 未包含内容

- MRI 大训练集和验证集
- Task 1B 提到的 mini MRI 数据集
- 自定义风格迁移内容图和风格图
- 训练模型、生成图片、日志或 checkpoint

这些内容被刻意排除，因为它们属于本地工作资产，而不是适合共享的仓库源材料。

## 目录说明

- `notebooks/`：只存放保留原件
- `assets/figures/`：随作业材料一起下载的参考图片
- `data/raw/mri_big/`：MRI 大数据集本地占位目录
- `data/raw/mri_mini/`：mini MRI 数据集本地占位目录
- `data/raw/style_inputs/content/`：内容图本地占位目录
- `data/raw/style_inputs/style/`：风格图本地占位目录
- `outputs/`：本地运行后的输出目录

## 适合上传 GitHub 的边界

本仓库适合上传 GitHub，因为它只追踪轻量、文档化且适合共享的材料，不追踪原始数据集和生成产物。每次推送前，请确认 `git status` 中不包含 `data/raw/` 或 `outputs/` 下的真实文件。

## 后续扩展方式

如果团队后续需要添加清理版 notebook、报告或实现代码，请放在新的文件或新目录中。请保持原始 notebook 不变，以便团队始终能回到最初下载的材料版本。
