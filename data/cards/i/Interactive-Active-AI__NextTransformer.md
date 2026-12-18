# Interactive-Active-AI/NextTransformer

⭐ 526 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Interactive-Active-AI/NextTransformer) · [官网](https://interactive-active-ai.github.io/NextTransformer/) · 组织维护 · 中文 README

**下一代 Transformer 架构的统一框架、基准与自动化研究平台**

在固定训练预算（49.152B tokens、算力匹配并审计）下训练与比较多种 Transformer 架构变体（循环深度、稀疏/线性注意力、残差变体与混合结构），所有结果以可审计的文件记录形式发布，并提供可复现协议、排行榜与观测台。提供 65 个 Dense/MoE 方法的 PyTorch 与 Hugging Face Transformers 统一 API；Arena v2 通过带 MCP 工具与计量算力的研究环境支持 agent 自主开展架构研究。面向研究者的快速路径在 PyPI 上，完整训练路径需要 GPU 集群。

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

- 65 个 Dense/MoE 方法在 PyTorch 与 Hugging Face Transformers 中使用同一 ID
- 统一协议：同数据、同 token 数、同优化器与调度，训练算力匹配 ±1% 并全程审计
- Arena v2 提供带 MCP 工具、计量算力与研究轨迹的 agent 研究环境
- 观测台提供学习曲线、可回放排行榜、22 个 CORE 任务与模型卡

## 适用场景

- 在固定算力预算下公平比较不同 Transformer 架构的训练效率
- 在自己的模型中复用 HC、mHC、AttnRes 等已验证模块
- 让 AI agent 在统一协议下自主研究新架构并提交结果

## 场景标签

`模型评测` `模型训练` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L3:  The comprehensive, cutting-edge open-source framework, benchmark and auto-research platform for next-generation Tra
> L44: Many architectures, one framework: attention, sparse, linear, looped, residual and hybrid models such as GQA, NSA, 
> L50: Agent-native research: hand the arena task to your agent; the full version, Arena v2, has been live since November 

## 星数曲线

```mermaid
xychart-beta
    title "Interactive-Active-AI/NextTransformer 星数(近 22 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18"]
    y-axis "stars" 477 --> 530
    line [481, 483, 487, 489, 492, 493, 498, 504, 506, 505, 508, 514, 516, 515, 516, 515, 519, 520, 522, 523, 518, 526]
```

2026-11-19 481 → 2026-12-18 526（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e69e9174811f` · [字段定义](../../DATASET.md)*
