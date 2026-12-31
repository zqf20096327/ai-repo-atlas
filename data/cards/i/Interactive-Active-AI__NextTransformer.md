# Interactive-Active-AI/NextTransformer

⭐ 530 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Interactive-Active-AI/NextTransformer) · [官网](https://interactive-active-ai.github.io/NextTransformer/) · 组织维护 · 中文 README

**面向研究者的下一代 Transformer 架构统一框架与基准平台**

统一框架，将 65 种 Dense 与 MoE 语言模型架构（52 Dense、13 MoE）接入同一训练器、数据管线与评估流程；所有模型在相同数据（49.152B tokens）、相同 FLOPs（±1%）预算下训练并评估，结果为可审计的文件记录。以 PyPI 包提供 PyTorch 与 Hugging Face Transformers 双 API，模型 ID 两端一致。另设 Arena v2：通过 MCP 工具、计量算力与研究轨迹，让 AI agent 在同一协议下自主研究新架构。完整训练路径面向 Linux/NVIDIA GPU，数据集约 600 GB。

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

- 65 种架构方法（Dense+MoE）共用统一训练器与评估协议
- PyTorch 与 Hugging Face Transformers 双 API，同一方法同一 ID
- 算力匹配基准协议：训练 compute ±1% 审计，全部结果文件化可复现
- Arena v2 支持带 MCP 工具与计量算力的 agent 自主架构研究

## 适用场景

- 在同一预算下公平对比不同注意力/循环深度/MoE 架构
- 在自己的 PyTorch 或 Transformers 模型中复用 mHC、AttnRes 等组件
- 让 agent 在固定协议与算力配额下自主开展架构实验
- 下载已评估模型的权重或查看学习曲线与排行榜

## 场景标签

`模型训练` `模型评测` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L44: Many architectures, one framework: attention, sparse, linear, looped, residual and hybrid models such as GQA, NSA, 
> L50: Agent-native research: hand the arena task to your agent; the full version, Arena v2, has been live since November 
> L79: NextTransformer 0.2.0 on PyPI includes **65 methods**

## 星数曲线

```mermaid
xychart-beta
    title "Interactive-Active-AI/NextTransformer 星数(近 20 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 506 --> 532
    line [508, 514, 516, 515, 516, 515, 519, 520, 522, 523, 518, 526, 525, 523, 526, 527, 528, 529, 530, 530]
```

2026-12-02 508 → 2026-12-31 530（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1224fcee4b5a` · [字段定义](../../DATASET.md)*
