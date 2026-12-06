# Interactive-Active-AI/NextTransformer

⭐ 515 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Interactive-Active-AI/NextTransformer) · [官网](https://interactive-active-ai.github.io/NextTransformer/) · 组织维护 · 中文 README

**下一代 Transformer/LLM 的统一训练评测基准与自动化架构研究平台**

在同一计算预算协议下训练与评测多种 Transformer 架构（稠密基线、循环深度、稀疏/线性注意力、残差变体与混合模型）：统一数据、token 数、优化器与检查点评估，计算量控制在 ±1% 内并全程审计，每条结果为可复核的文件记录。提供观测站（学习曲线、排行榜、模型卡）、MoE 赛道与 agent 可参与的 Arena 自动研究环境。面向架构研究者与 agent 研究者，要求 Linux 与 NVIDIA GPU，经 uv 从源码安装。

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

- 多架构共用一套训练器、数据管线与评估：GQA、NSA、MoBA、GDN、Ouro 等按家族组织
- 计算匹配协议：同数据同 FLOPs 训练，±1% 准入、±2% 全程审计
- Arena v2：带 MCP 工具、计量算力与研究轨迹的 agent 自动架构研究环境
- 47 个已审计运行的排行榜、22 个 CORE 评测任务与 Hugging Face 模型权重

## 适用场景

- 在固定训练预算下对比不同注意力与架构变体的表现
- 让 LLM agent 在同一协议下提出并训练新架构、进入排行榜
- 复现或提交自己的架构方法参与社区基准

## 场景标签

`模型评测` `模型训练` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L3:  The comprehensive, cutting-edge open-source framework, benchmark and auto-research platform for next-generation Tra
> L25: result is an audited, file-backed record, and AI agents can research new architectures under the very same rules.
> L181: > **Arena v2 is live.** Autonomous agent research is supported end to end: a research gym with MCP

## 星数曲线

```mermaid
xychart-beta
    title "Interactive-Active-AI/NextTransformer 星数(近 25 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 0 --> 566
    line [16, 87, 393, 402, 404, 408, 411, 412, 421, 457, 476, 481, 483, 487, 489, 492, 493, 498, 504, 506, 505, 508, 514, 516, 515]
```

2026-11-01 16 → 2026-12-06 515（+499）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `0e19cacdf32a` · [字段定义](../../DATASET.md)*
