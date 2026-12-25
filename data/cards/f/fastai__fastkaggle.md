# fastai/fastkaggle

⭐ 57 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/fastai/fastkaggle) · [官网](https://fastai.github.io/fastkaggle/) · 个人维护

**简化 Kaggle 竞赛与数据集操作的 Python 工具库**

作者在 Kaggle 上使用的实用函数集合库。提供 iskaggle 环境判断、setup_comp 获取比赛数据路径（必要时自动下载并补装缺失模块）、competition_submit 提交预测文件、push_notebook 推送笔记本、import_kaggle 调用 Kaggle API 等功能；数据集部分支持把 pip 库打包上传为 Kaggle 数据集（单个库或 requirements.txt 批量），用于无网络推理比赛中离线安装依赖。需要 Python 3.10+ 与 Kaggle API 凭据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- setup_comp 自动下载比赛数据并在 Kaggle 上补装缺失模块
- competition_submit/push_notebook 覆盖提交与笔记本推送流程
- 将 pip 库打包为 Kaggle 数据集，支持离线推理比赛的依赖安装
- iskaggle 判断本地与 Kaggle 环境

## 适用场景

- 参加 Kaggle 比赛时快速拉取数据和提交结果
- 为无网络推理比赛准备离线依赖数据集
- 在 Kaggle 与本地环境间复用同一套脚本

## 场景标签

 · 领域:机器学习/竞赛工具

## 证据(README 行号)

> L17: This little library is where I'll be putting snippets of stuff which are useful on Kaggle. Functionality includes t
> L29: It provides a `setup_comp` function which gets a path to the data for a competition, downloading it if needed, and 
> L43: This section is designed to make uploading pip libraries to kaggle datasets easy. There's 2 primary high level func

## 星数曲线

```mermaid
xychart-beta
    title "fastai/fastkaggle 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 55 --> 58
    line [56, 57, 56, 57, 57]
```

2026-11-26 56 → 2026-12-25 57（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a3c4eff3de04` · [字段定义](../../DATASET.md)*
