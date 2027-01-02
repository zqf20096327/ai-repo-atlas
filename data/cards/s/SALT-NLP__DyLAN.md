# SALT-NLP/DyLAN

⭐ 223 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/SALT-NLP/DyLAN) · 组织维护

**面向科研者的 LLM 多智能体协作框架，动态组队解推理与代码任务**

论文《Dynamic LLM-Agent Network》的官方实现：将多个 LLM agent 视作网络中的神经单元，按任务查询构建动态交互架构，配合推理时 agent 选择与早停机制；并提出基于 Agent Importance Score 的无监督自动 agent 团队优化算法。代码按 MATH、MMLU、HumanEval 三个基准组织，附带实验记录与任意查询 demo。运行需 OpenAI API key 并自行下载数据集；README 还包含实现勘误：主分支 HumanEval 答案收集问题一行修复，main-v2 分支含排名选择与语法检查两处修正。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 动态架构下的多轮 agent 交互，含推理时 agent 选择与早停机制
- 基于 Agent Importance Score 的自动 agent 团队优化
- 提供 MATH/MMLU/HumanEval 三个基准的代码与实验记录
- 提供任意查询的 demo，代码按多层感知机（LLMLP）风格实现

## 适用场景

- 复现论文中推理与代码生成任务的实验结果
- 用 demo 对任意查询运行多智能体协作
- 研究 agent 团队优化与重要性评分机制

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L22: In this work, we propose to construct a strategic team of agents communicating in a dynamic interaction architectur
> L71: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "SALT-NLP/DyLAN 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 222 --> 224
    line [223, 223]
```

2027-01-01 223 → 2027-01-02 223（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ce19605b9400` · [字段定义](../../DATASET.md)*
