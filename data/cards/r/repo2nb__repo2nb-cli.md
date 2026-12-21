# repo2nb/repo2nb-cli

⭐ 18 · Python · MIT · 推送 2026-11-13 · [GitHub](https://github.com/repo2nb/repo2nb-cli) · 个人维护

**把本地训练代码仓库转成 Kaggle/Colab 可运行 notebook 的 CLI**

Python CLI 工具，将本地代码仓库转换为自包含的 .ipynb notebook，设计为在 Kaggle 免费 GPU 环境运行，也支持 Google Colab。机制包括：将文件树翻译为按序排列的 %%writefile 代码块、自动过滤缓存/虚拟环境/大文件、从 poetry/uv/requirements.txt/pyproject.toml 或 import 推断依赖并生成 pip install 单元、提供 reverse 从 notebook 还原仓库、sync 增量同步、内置官方 kaggle CLI 完成本地上传运行。定位为学生与爱好者，需 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地仓库自动转换为 %%writefile 块的 notebook
- 依赖自动检测：poetry/uv/requirements.txt/pyproject.toml/import
- 内置官方 kaggle CLI，无需在 Kaggle 内使用 GitHub token
- reverse 与 sync 支持双向还原与增量更新

## 适用场景

- 把分散在多目录的训练代码一键搬到 Kaggle 免费 GPU 上跑
- 本地改完代码后增量同步已上传的 Kaggle notebook
- 为 Colab 生成带 Git 工作流的 notebook

## 场景标签

 · 领域:机器学习工作流/开发工具

## 证据(README 行号)

> L10: repo2nb CLI is an open-source Python CLI tool that converts a local code repository into a self-contained Jupyter n
> L25: > This project is intended for personal and academic projects. It is specifically designed for students and hobbyis

## 星数曲线

```mermaid
xychart-beta
    title "repo2nb/repo2nb-cli 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-22 18 → 2026-12-21 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `31f82a60d266` · [字段定义](../../DATASET.md)*
