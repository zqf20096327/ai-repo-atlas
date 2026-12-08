# Interactive-Active-AI/NextTransformer

⭐ 516 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Interactive-Active-AI/NextTransformer) · [官网](https://interactive-active-ai.github.io/NextTransformer/) · 组织维护 · 中文 README

**面向研究者的下一代 Transformer 架构训练与基准平台**

在统一协议下训练与评测多种 Transformer 变体（线性/稀疏注意力、循环深度、残差流、MoE 等约 40 个模型）：相同数据 49.152B tokens、相同 FLOPs（±1%）与相同检查点评估，结果以文件化审计记录保存并汇入在线观测台（学习曲线、排行榜、模型卡）。面向从事语言模型架构研究的科研人员与 AI agent：提供插件提交流程、Slurm/多节点训练脚本，以及带 MCP 工具与计量算力的 Arena v2 自主研究平台。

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

- 统一协议下的 compute-matched 训练与评测（±1% 算力对齐、全程审计）
- 涵盖 Baseline/Residual/Looped/Sparse/Linear/Hybrid 六族模型的共享训练器与数据管线
- Agent 原生研究入口：Arena v2 提供研究 gym、MCP 工具与计量算力
- 模型权重发布在 Hugging Face，含观测台排行榜与训练回放

## 适用场景

- 在固定算力预算下公平对比不同注意力/架构变体
- 让 LLM agent 按 same protocol 自主提出并训练新架构
- 复现或提交 MoE 轨道的稀疏专家模型实验

## 场景标签

`模型评测` `科研工具` `模型训练` · 领域:评测与运维

## 证据(README 行号)

> L3:  The comprehensive, cutting-edge open-source framework, benchmark and auto-research platform for next-generation Tra
> L22: **When the training budget is fixed, how should a language model spend its computation?** NextTransformer trains
> L46: Agent-native research: hand the arena task to your agent; the full version, Arena v2, has been live since November 

## 星数曲线

```mermaid
xychart-beta
    title "Interactive-Active-AI/NextTransformer 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 381 --> 528
    line [393, 402, 404, 408, 411, 412, 421, 457, 476, 481, 483, 487, 489, 492, 493, 498, 504, 506, 505, 508, 514, 516, 515, 516, 516]
```

2026-11-08 393 → 2026-12-08 516（+123）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `14c28efd9564` · [字段定义](../../DATASET.md)*
