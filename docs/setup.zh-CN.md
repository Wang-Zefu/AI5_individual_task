# 环境与使用说明

## 克隆仓库

```bash
git clone <你的-github-仓库地址>
cd moodle_assignment_bundle
```

## 建议环境

队友至少需要一个能够打开 Jupyter notebook 的 Python 环境。一个轻量方案如下：

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install notebook jupyterlab
```

如果团队后续需要完整执行 notebook，则还需要根据原始 notebook 内容补充机器学习相关依赖。

## 打开材料的最小步骤

```bash
jupyter lab
```

然后打开 `notebooks/` 下的文件即可。

## 缺失数据放置位置

- MRI 大数据集：`data/raw/mri_big/`
- mini MRI 数据集：`data/raw/mri_mini/`
- 风格迁移内容图：`data/raw/style_inputs/content/`
- 风格迁移风格图：`data/raw/style_inputs/style/`

这些本地文件不要提交到 Git。

## 输出目录

如果队友运行 notebook 并生成输出，请放到 `outputs/` 或其他本地目录中，并保持不纳入 Git。

## 关于原始路径的重要说明

本仓库保留了原始 notebook，没有改动其内容。因此，部分相对图片路径可能仍然反映原始下载布局，而不是当前仓库布局。这是本版本以“归档”为主的预期行为。

## 常见问题

### 为什么有些数据集缺失？

因为本仓库的目标是安全上传 GitHub 并便于协作，而不是打包大型原始数据集。

### 为什么没有清理 notebook？

保留原件是仓库设计的一部分。任何清理版或适配版都应作为新文件创建，而不是直接重写保留的原始 notebook。
