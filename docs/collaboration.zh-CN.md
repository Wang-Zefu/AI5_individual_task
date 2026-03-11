# 协作规范

## 队友可以修改什么

- `docs/` 下的说明文档
- `README.md`、`.gitignore`、GitHub 模板等仓库组织文件
- 放在保留原件之外的新 notebook 或分析文件

## 队友默认不应修改什么

- `notebooks/Assignment-Task-1-Moodle.ipynb`
- `notebooks/Assignment-Task-2-Moodle.ipynb`
- `data/raw/` 下的任何本地数据集

## 分支工作流

请使用功能分支，而不是直接推送到默认分支。

推荐命名：

- `codex/docs-update`
- `codex/repo-setup`
- `codex/notebook-copy`
- `codex/team-experiment-<name>`

## Pull Request 规则

每个 Pull Request 都应说明：

- 是否修改了原始 notebook
- 是否引入了新的大文件
- 是否需要队友手动补充缺失数据
- 是否只影响结构或文档

## 仅文档修改

如果 Pull Request 只改文档，请在标题或描述中明确写出。例如：`docs: clarify dataset placement`。

## 如何避免把数据提交到 Git

- 不要把真实数据集加入 `data/raw/`
- 不要把生成图片或日志加入 `outputs/`
- 新增本地工作目录前先检查 `.gitignore`
- 每次提交前运行 `git status`

## 如何新增队友自己的材料

如果队友想加入自己的实验内容，请创建新文件或专用目录，例如 `notebooks/team/`。不要替换保留的原始 notebook。
