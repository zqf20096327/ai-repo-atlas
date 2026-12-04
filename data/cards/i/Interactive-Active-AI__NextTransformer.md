# Interactive-Active-AI/NextTransformer

⭐ 514 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/Interactive-Active-AI/NextTransformer) · [官网](https://interactive-active-ai.github.io/NextTransformer/) · 组织维护 · 中文 README

**下一代 Transformer 架构的训练、基准测试与自动化研究平台**

PyTorch 框架，将循环深度、稀疏/线性注意力、残差流变体及混合架构接入同一训练器、数据管线与评估协议：所有模型在相同数据（49.152B tokens）、相同理论 FLOPs、相同检查点上训练与评估，结果经审计落盘。面向研究者在固定算力预算下比较架构，支持通过插件提交新方法；并提供 agent 可参与的 Arena v2 研究竞技场（MCP 工具、计量算力）。要求 Linux 与 NVIDIA GPU，数据准备需约 600 GB 数据集。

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

- 多架构共享训练器/数据管线/评估（GQA、NSA、MoBA、GDN、KDA、looped 等）
- 算力匹配协议：训练 FLOPs ±1% 准入、全程 ±2% 审计
- Arena v2 agent-native 研究：research gym 含 MCP 工具、计量算力与研究轨迹
- 模型权重发布于 Hugging Face 组织与排行榜

## 适用场景

- 在统一协议下对比稀疏/线性注意力等架构的训练效率
- 提交自有架构插件并进入公共排行榜
- 让 LLM agent 在同一规则下自主研究新架构

## 场景标签

`模型训练` `模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L3:  The comprehensive, cutting-edge open-source framework, benchmark and auto-research platform for next-generation Tra
> L22: **When the training budget is fixed, how should a language model spend its computation?** NextTransformer trains
> L45: Agent-native research: hand the arena task to your agent; the full version, Arena v2, has been live since November 

## 星数曲线

```mermaid
xychart-beta
    title "Interactive-Active-AI/NextTransformer 星数(近 24 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 0 --> 563
    line [16, 87, 393, 402, 404, 408, 411, 412, 421, 457, 476, 481, 483, 487, 489, 492, 493, 498, 504, 506, 505, 508, 514, 514]
```

2026-11-01 16 → 2026-12-04 514（+498）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `43ed439aaa6b` · [字段定义](../../DATASET.md)*
