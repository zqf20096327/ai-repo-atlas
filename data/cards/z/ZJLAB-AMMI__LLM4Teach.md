# ZJLAB-AMMI/LLM4Teach

⭐ 59 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/ZJLAB-AMMI/LLM4Teach) · [官网](https://arxiv.org/abs/2311.13373) · 组织维护 · 中文 README

**LLM 蒸馏指导 RL 智能体训练的研究代码库**

实现 LLM4Teach 框架的论文配套代码：以 LLM 作为 teacher 智能体提供高层指令，通过策略蒸馏训练更小的专用 student RL 智能体，使其以更少数据完成训练，并可经环境反馈进一步优化。基于 ChatGLM API 或本地部署的 Vicuna（FastChat）作为 teacher，实验覆盖 MiniGrid 与 Habitat 具身环境，从 main.py 入口运行训练与评估，默认启用 Tensorboard 日志。面向需复现论文结果的 RL/具身智能研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM teacher 指导下的策略蒸馏训练框架
- 支持 ChatGLM（API 方式）与 Vicuna（FastChat 本地部署）两种 teacher
- MiniGrid 与 Habitat 具身环境实验，main.py 统一入口
- 默认 Tensorboard 日志，支持训练恢复与对比

## 适用场景

- 复现 IJCAI 2024 论文中的 MiniGrid/Habitat 实验
- 研究 LLM 先验知识向小型 RL 智能体的蒸馏
- 在低采样效率任务上探索 LLM 引导的 RL 训练

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L4: Recent studies have uncovered the potential of Large Language Models (LLMs) in addressing complex sequential decisio
> L7: This repo is intended to serve as a foundation with which you can reproduce the results of the experiments detailed 

## 星数曲线

```mermaid
xychart-beta
    title "ZJLAB-AMMI/LLM4Teach 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-14", "2026-12-30", "2027-01-01"]
    y-axis "stars" 56 --> 60
    line [57, 58, 59, 59]
```

2026-12-03 57 → 2027-01-01 59（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `640f764fddf0` · [字段定义](../../DATASET.md)*
