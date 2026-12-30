# mbzuai-oryx/LoopedWSP

⭐ 254 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/mbzuai-oryx/LoopedWSP) · [官网](https://mbzuai-oryx.github.io/LoopedWSP/) · 组织维护

**发布 LLM 手写权重的循环 transformer 及算法推理实验结果**

MBZUAI 团队的研究成果仓库：提出 looped weight-space programming，由 Claude Opus 5.5 在 Claude Code 会话中不经训练直接设定小型 transformer 的全部权重，用于求解 Maze-Hard、Sudoku-Extreme、Tower of Hanoi、GraphWalks 等十个算法推理任务。仓库内含十个 transformer 的权重文件与统一运行脚本 run.py（仅需 Python 3 与 numpy）、各实验的原始 prompt、论文与博客链接、Hugging Face 权重与在线 demo。面向算法推理与可解释性研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- weights/ 目录含十个 transformer 权重及单一 run.py 运行脚本
- 依赖仅 Python 3 与 numpy，无训练流程
- prompts/ 目录保存各实验发送给 Claude 的原始提示词
- 权重同时发布于 Hugging Face 并提供浏览器内 demo

## 适用场景

- 复现论文中迷宫、数独、汉诺塔等任务的求解结果
- 研究循环 transformer 在长程算法推理上的机制
- 对比 LLM 手写权重与梯度下降训练得到的模型

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L17:  arXiv paper 2612.41432
> L36: The weights of every transformer and the prompts Claude received are all in this repository.
> L60: The `weights/` folder holds ten of the transformers together with `run.py`, one short script that runs any of them.

## 星数曲线

```mermaid
xychart-beta
    title "mbzuai-oryx/LoopedWSP 星数(近 18 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 125 --> 265
    line [136, 139, 144, 148, 149, 150, 151, 152, 153, 154, 155, 156, 157, 158, 162, 183, 224, 254]
```

2026-12-01 136 → 2026-12-30 254（+118）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `24b6111c0b9c` · [字段定义](../../DATASET.md)*
