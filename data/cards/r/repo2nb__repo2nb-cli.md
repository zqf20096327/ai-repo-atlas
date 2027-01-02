# repo2nb/repo2nb-cli

⭐ 18 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/repo2nb/repo2nb-cli) · 个人维护

**把本地训练代码仓转成 notebook 并上传 Kaggle/Colab 运行的 CLI**

repo2nb 是一个 Python 命令行工具：将本地代码仓库转换为自包含的 .ipynb notebook，面向 Kaggle（默认）或 Google Colab。它捆绑官方 kaggle CLI，支持在 Kaggle 上直接运行命令、下载产出文件、将报错映射回本地文件与行号，并提供依赖自动检测、敏感文件过滤、断点续跑、参数扫描、双向合并与逆向还原（notebook→仓库）等功能。定位为学生与爱好者利用 Kaggle 免费 GPU 运行个人/学术项目，明确不面向大型企业级仓库。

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

- 将本地文件树转为有序的 %%writefile 块生成 notebook
- run/collect 在 Kaggle 执行本地命令并回传产出文件
- 依赖自动检测并生成单个 pip install 单元
- trace 将 notebook 报错映射到本地文件与行号

## 适用场景

- 在 Kaggle 免费 GPU 上跑本地训练脚本并取回结果
- 把分散多文件的项目打包成可上传的 notebook
- 长时间训练在会话限制前停止后用 --resume 续跑
- 多组超参设置扫描后汇总到一张表对比

## 场景标签

 · 领域:开发工具/机器学习工作流

## 证据(README 行号)

> L10: **Run your local Python repo on Kaggle's free GPUs, and bring the results, errors and edits back.**
> L41: Requires **Python 3.11+**. Installation also includes the official `kaggle` CLI.
> L69: - **Local Kaggle Workflow**: Includes the official Kaggle CLI for notebook uploads, downloads, and runs; no GitHub 

## 星数曲线

```mermaid
xychart-beta
    title "repo2nb/repo2nb-cli 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-03 18 → 2027-01-02 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `5278a0ac205d` · [字段定义](../../DATASET.md)*
