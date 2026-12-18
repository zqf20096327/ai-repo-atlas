# Interactive-Active-AI/NextTransformer

⭐ 525 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Interactive-Active-AI/NextTransformer) · [官网](https://interactive-active-ai.github.io/NextTransformer/) · 组织维护 · 中文 README

**面向研究者的下一代 Transformer 架构训练与基准评测框架**

在同一计算预算协议下训练和比较循环深度、稀疏/线性注意力、残差流变体与混合架构的语言模型：统一 49.152B token 数据、匹配训练 FLOPs 并全程审计，结果以可审计文件记录并提供学习曲线、排行榜与模型卡观测台。提供 PyPI 库统一接入 65 种 Dense/MoE 方法（PyTorch 与 Hugging Face Transformers 双 API），并设 Arena v2 供 AI agent 在相同规则下自主研究新架构。快速上手训练需 Linux、NVIDIA GPU 与约 600 GB 数据集。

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

- 65 种 Dense/MoE 方法统一 API，同一 ID 兼容 PyTorch 与 Hugging Face Transformers
- 计算匹配协议：同数据、同 token 数、±1% FLOPs 匹配并全程审计
- Arena v2 提供 MCP 工具、计量算力与研究轨迹的 agent 原生研究环境
- 观测台提供学习曲线、排行榜、22 个 CORE 任务与模型卡

## 适用场景

- 在固定训练预算下比较不同注意力/残差架构的语言模型
- 在自己的模型中复用 HC、mHC、AttnRes 等方法实现
- 让 AI agent 在统一协议下自主开展架构研究
- 查阅已审计的 Dense/MoE 基线训练结果与模型权重

## 场景标签

`模型评测` `模型训练` · 领域:评测与运维

## 证据(README 行号)

> L3:  The comprehensive, cutting-edge open-source framework, benchmark and auto-research platform for next-generation Tra
> L50: Agent-native research: hand the arena task to your agent; the full version, Arena v2, has been live since November 
> L80: (52 Dense, 13 MoE). Each method has the same ID in **PyTorch** and **Hugging Face Transformers**.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6479bfc6fd15` · [字段定义](../../DATASET.md)*
