# Interactive-Active-AI/NextTransformer

⭐ 518 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Interactive-Active-AI/NextTransformer) · [官网](https://interactive-active-ai.github.io/NextTransformer/) · 组织维护 · 中文 README

**下一代 Transformer/LLM 研究框架：统一训练基准与自动架构研究平台**

面向 Transformer 架构研究的开源框架：在固定数据（49.152B tokens）、相同训练 FLOPs 与相同检查点的契约下训练与对比循环深度、稀疏/线性注意力、残差变体与混合架构。提供 PyPI 包（65 种 Dense/MoE 方法），每种方法在 PyTorch 与 Hugging Face Transformers 中使用同一 ID；结果为文件化审计记录，并在 observatory 中提供学习曲线、排行榜与模型卡。完整训练路径需 NVIDIA GPU、约 600 GB 数据集与 uv 环境；AI agent 可通过带 MCP 工具与计量算力的 Arena 平台在同一协议下开展架构研究。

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

- 65 种 Dense/MoE 架构方法统一 API，PyTorch 与 Hugging Face Transformers 同 ID
- compute-matched 训练协议：同数据、同 FLOPs（±1%/±2%）同评估点对比
- Agent-native 研究平台 Arena v2：MCP 工具、计量算力与研究轨迹
- observatory 提供学习曲线、可回放排行榜与模型卡

## 适用场景

- 在固定算力预算下公平对比不同 Transformer 架构
- 在自己的 PyTorch/Transformers 模型中复用 HC、mHC、AttnRes 等组件
- 让 AI agent 在同一协议下自主开展架构研究
- 下载已训练模型权重并在排行榜上查看评估结果

## 场景标签

`模型训练` `模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L3:  The comprehensive, cutting-edge open-source framework, benchmark and auto-research platform for next-generation Tra
> L25: result is an audited, file-backed record, and AI agents can research new architectures under the very same rules.
> L49: Agent-native research: hand the arena task to your agent; the full version, Arena v2, has been live since November 

## 星数曲线

```mermaid
xychart-beta
    title "Interactive-Active-AI/NextTransformer 星数(近 23 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 472 --> 527
    line [476, 481, 483, 487, 489, 492, 493, 498, 504, 506, 505, 508, 514, 516, 515, 516, 515, 519, 520, 522, 523, 518, 518]
```

2026-11-18 476 → 2026-12-17 518（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `be41cf5c31d4` · [字段定义](../../DATASET.md)*
