# Yangs-AI/Younger

⭐ 32 · Python · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/Yangs-AI/Younger) · [官网](https://datasets.yangs.ai/younger) · 组织维护

**AI 生成神经网络架构数据集 Younger 的代码与工具包**

维护 Younger 数据集相关代码与应用的仓库。以 monorepo 形式组织多个子包（kernel、logics-ir、apps-dl 等），通过 Git submodules 连接，各子包独立发布到 GitHub 与 PyPI；核心包通过 extras 安装可选功能组，运行时依赖含 ONNX、torch、torch-geometric、networkx 等。当前 Bench 包与 Conda 分发推迟，数据集首次发布准备中。面向使用该数据集的研究者与开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 生成神经网络架构数据集（AIGNNA）的官方代码库
- monorepo + Git submodules 的多子包发布机制，kernel/logics/apps 独立发版
- pip extras 按需安装功能组（logics=IR、apps=深度学习工具）
- 依赖 torch-geometric、ONNX、networkx 等处理神经网络架构数据

## 适用场景

- 获取并使用 Younger 数据集开展研究
- 安装子包处理或加载神经网络架构数据
- 引用论文时获取对应版本的代码（paper 分支）

## 场景标签

 · 领域:AI 数据集/科研资源

## 证据(README 行号)

> L3: This repository maintains all code related to using the Younger dataset and its related applications.
> L94: 1. Yang, Z., Gao, W., Peng, L., Huang, Y., Tang, F., & Zhan, J. (2024). Younger: The First Dataset for Artificial I

## 星数曲线

```mermaid
xychart-beta
    title "Yangs-AI/Younger 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-11 32 → 2026-12-10 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `38ef3d9eaeea` · [字段定义](../../DATASET.md)*
