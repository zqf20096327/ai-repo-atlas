# Interactive-Active-AI/NextTransformer

⭐ 522 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Interactive-Active-AI/NextTransformer) · [官网](https://interactive-active-ai.github.io/NextTransformer/) · 组织维护 · 中文 README

**新一代 Transformer 架构的训练基准与自动化研究平台**

在同一协议下训练与评测多种 Transformer 架构变体（残差、循环深度、稀疏/线性注意力、MoE、混合模型）：统一数据（ClimbMix 固定版本 49.152B tokens）、统一优化器与训练 FLOPs（±1% 匹配、全程审计），结果以文件化记录形式发布，附学习曲线、排行榜、模型卡与在线 observatory。面向架构研究者，支持以插件形式提交新方法，并提供 Arena v2 让 LLM agent 通过 MCP 工具在同等规则下自主开展架构研究。需 Linux、NVIDIA GPU、uv 环境，训练数据约 600 GB。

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

- 计算匹配的统一训练协议：同数据、同 token 数、同 FLOPs（±1%）与同检查点评测
- 模型动物园覆盖多家族：GQA、NSA、MoBA、GDN、KDA、Ouro、AttnRes、GDN+SWA 等，共享训练器与数据管线
- Agent 原生研究 Arena v2：带 MCP 工具、计量算力与研究轨迹的研究环境
- MoE 赛道以 MoE-CORE 精度加权基准评分，结果经准入与运行期审计

## 适用场景

- 在公平协议下对比不同注意力/架构变体的训练效果
- 把自己的新架构作为插件提交并进入排行榜
- 让 LLM agent 在同一基准下自主提出并训练新架构
- 在 observatory 浏览各 run 的学习曲线与模型卡

## 场景标签

`模型评测` `模型训练` · 领域:评测与运维

## 证据(README 行号)

> L3:  The comprehensive, cutting-edge open-source framework, benchmark and auto-research platform for next-generation Tra
> L25: result is an audited, file-backed record, and AI agents can research new architectures under the very same rules.
> L41: Many architectures, one framework: attention, sparse, linear, looped, residual and hybrid models such as GQA, NSA, 

## 星数曲线

```mermaid
xychart-beta
    title "Interactive-Active-AI/NextTransformer 星数(近 23 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 401 --> 533
    line [412, 421, 457, 476, 481, 483, 487, 489, 492, 493, 498, 504, 506, 505, 508, 514, 516, 515, 516, 515, 519, 520, 522]
```

2026-11-14 412 → 2026-12-13 522（+110）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `a7940318e1be` · [字段定义](../../DATASET.md)*
