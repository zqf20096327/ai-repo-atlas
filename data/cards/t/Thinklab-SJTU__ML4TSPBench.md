# Thinklab-SJTU/ML4TSPBench

⭐ 47 · C · 推送 2026-12-23 · [GitHub](https://github.com/Thinklab-SJTU/ML4TSPBench) · 组织维护

**TSP 机器学习求解方法的统一基准与模块化工具库**

ICLR 2025 论文 ML4TSP 的官方实现：将主流学习与搜索算法整合进可插拔的统一流水线，用于透明消融和方法设计原则研究。附带 ML4CO-Kit 通用骨架与工具集（基线求解器、数据生成、可视化、评估器、后处理），代码重组为 ml4tsp 库，约十行核心代码即可在不同设置下训练与测试模型。数据集与预训练检查点经 Google Drive 下载，提供 conda 环境与脚本训练/测试流程。面向组合优化研究者，供复现论文结果与开发学习方法。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可插拔统一流水线整合学习与搜索算法，支持透明消融
- ML4CO-Kit 工具集：骨架、基类、传统求解器基线、数据生成、评估器与后处理
- 约十行核心 Python 代码完成模型训练与测试
- 提供预训练检查点与数据集下载、generate.py 自生成数据

## 适用场景

- 复现 ICLR 2025 ML4TSP 论文的基准结果
- 在统一框架下训练和测试学习型 TSP 求解器
- 为其他组合优化问题适配学习方法开发
- 生成不同分布的 TSP 数据集并获取参考解

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Official implementation of **ICLR 2025** paper: "Unify ML4TSP: Drawing Methodological Principles for TSP and Beyond 
> L13: This repository integrates existing mainstream machine learning and search algorithms for the TSP problem, implemen
> L23: This toolkit focuses on facilitating method development while allowing room for customization of problem-specific i

## 星数曲线

```mermaid
xychart-beta
    title "Thinklab-SJTU/ML4TSPBench 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 46 --> 48
    line [47, 47]
```

2026-12-24 47 → 2026-12-26 47（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5c600fcb0219` · [字段定义](../../DATASET.md)*
