# Interactive-Active-AI/NextTransformer

⭐ 528 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Interactive-Active-AI/NextTransformer) · [官网](https://interactive-active-ai.github.io/NextTransformer/) · 组织维护 · 中文 README

**面向研究者的下一代 Transformer/LLM 框架与算力匹配基准平台**

以统一协议训练与评估下一代语言模型架构的 PyTorch 框架与基准平台：在相同数据（49.152B tokens）、相同理论 FLOPs、相同 checkpoint 下对比递归深度、稀疏/线性注意力、残差变体与混合模型，结果为经审计的文件记录。0.2.0 版在 PyPI 提供 65 个 Dense/MoE 方法，与 PyTorch 和 Hugging Face Transformers 共用同一 ID，另含观测站（学习曲线、排行榜、模型卡）与 Agent 原生研究 Arena（MCP 工具、计量算力）。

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

- 65 个 Dense/MoE 方法在 PyTorch 与 Hugging Face Transformers 间统一 API
- 算力匹配协议：训练算力对齐 ±1%，全程审计
- Agent 原生 Arena v2：通过带 MCP 工具的研究 gym 自主研究架构
- 模型动物园按 Baseline/Residual/Looped/Sparse/Linear/Hybrid 等家族组织

## 适用场景

- 在相同训练预算下对比不同注意力与架构变体
- 复用 HC、mHC、AttnRes 等模块构建自己的模型
- 让 AI agent 在统一协议下开展架构研究
- 查询排行榜与训练曲线选择参考配置

## 场景标签

`模型训练` `模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L3:  The comprehensive, cutting-edge open-source framework, benchmark and auto-research platform for next-generation Tra
> L44: Many architectures, one framework: attention, sparse, linear, looped, residual and hybrid models such as GQA, NSA, 
> L79: NextTransformer 0.2.0 on PyPI includes **65 methods**

## 星数曲线

```mermaid
xychart-beta
    title "Interactive-Active-AI/NextTransformer 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 490 --> 531
    line [493, 498, 504, 506, 505, 508, 514, 516, 515, 516, 515, 519, 520, 522, 523, 518, 526, 525, 523, 526, 527, 528, 528]
```

2026-11-25 493 → 2026-12-24 528（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7a1b0b991209` · [字段定义](../../DATASET.md)*
