# jakubpeleska/redelex

⭐ 25 · Jupyter Notebook · MIT · 推送 2026-12-20 · [GitHub](https://github.com/jakubpeleska/redelex) · [官网](https://relational.fel.cvut.cz/) · 个人维护

**关系数据库上开发与评估深度学习模型的 Python 框架**

ReDeLEx 是用于开发和评估关系深度学习（RDL）模型的 Python 框架：将 SQL 关系数据库转换为适合图神经网络处理的异质图表示，支持静态与时序任务，通过 RelBench 接口与 CTU 仓库（70+ 数据集）集成，可对 RDL 模型与经典 ML 模型（LightGBM、Propositionalization）做结构化比较。任务涵盖节点级预测、链接预测与预训练。安装用 pip；开发环境要求 Python 3.12，仅支持 Linux x86_64、macOS arm64 与 Windows x86_64（不支持 Intel Mac）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQL 数据库直连并转换为异质图表示
- 自动属性类型推断与编码（类别/数值/文本/时间）
- 接入 CTU 仓库 70+ 关系数据集，完全集成 RelBench 接口
- 支持 RDL 与经典 ML 模型的结构化基准比较

## 适用场景

- 把关系数据库转成图后做节点级预测或链接预测
- 在 70+ 关系数据集上做时序分类基准实验
- 比较图神经网络与传统 ML（LightGBM 等）在关系数据上的表现

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L10: **ReDeLEx** (Relational Deep Learning Exploration) is a Python framework for the development and evaluation of **Re
> L12: It provides tools to transform SQL databases into heterogeneous graph representations suitable for Graph Neural Net

## 星数曲线

```mermaid
xychart-beta
    title "jakubpeleska/redelex 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-22 25 → 2026-12-21 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d7b4ad884420` · [字段定义](../../DATASET.md)*
