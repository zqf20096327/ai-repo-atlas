# Interactive-Active-AI/NextTransformer

⭐ 532 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Interactive-Active-AI/NextTransformer) · [官网](https://interactive-active-ai.github.io/NextTransformer/) · 组织维护 · 中文 README

**面向研究者的下一代 Transformer/LLM 统一框架与算力对齐基准平台**

NextTransformer 提供统一的 PyTorch 与 Hugging Face Transformers API，覆盖 65 种 Dense 与 MoE 架构方法（GQA、NSA、DeltaNet、RWKV-7 等），在同一数据（49.152B tokens）与相同训练 FLOPs 协议下训练并评估。它同时是一个 auto-research 平台：Arena v2 提供带 MCP 工具与计量算力的研究环境，供 AI agent 在同一协议下研究新架构；结果以可审计的文件记录形式发布于观测台与排行榜。快速上手用 pip 安装即可在 CPU 上初始化小模型；完整训练流程要求 Linux、NVIDIA GPU（8 GPU 节点起）与约 600 GB 数据集。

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

- 统一 API 覆盖 65 种 Dense/MoE 方法，PyTorch 与 HF Transformers 同 ID
- 算力匹配基准协议：同数据、同 FLOPs（±1% 准入、±2% 全程）、同检查点评估
- Arena v2 agent 原生研究：MCP 工具、计量算力与研究轨迹
- 观测台提供学习曲线、可回放排行榜、22 个 CORE 任务与模型卡

## 适用场景

- 在自己的模型中复用 GDN、mHC、AttnRes 等注意力与残差组件
- 在固定算力预算下公平对比不同语言模型架构
- 让 AI agent 在标准化协议下自主研究新架构
- 从 Hugging Face 下载已评估架构的模型权重

## 场景标签

`模型训练` `模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L44: Many architectures, one framework: attention, sparse, linear, looped, residual and hybrid models such as GQA, NSA, 
> L50: Agent-native research: hand the arena task to your agent; the full version, Arena v2, has been live since November 
> L79: NextTransformer 0.2.0 on PyPI includes **65 methods**

## 星数曲线

```mermaid
xychart-beta
    title "Interactive-Active-AI/NextTransformer 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 513 --> 533
    line [514, 516, 515, 516, 515, 519, 520, 522, 523, 518, 526, 525, 523, 526, 527, 528, 529, 530, 532, 532]
```

2026-12-04 514 → 2027-01-02 532（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `28f207f65f1d` · [字段定义](../../DATASET.md)*
