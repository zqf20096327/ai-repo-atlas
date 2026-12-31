# MigoXLab/dingo

⭐ 774 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/MigoXLab/dingo) · [官网](https://dingo.openxlab.org.cn/) · 组织维护 · 中文 README

**面向 ML 从业者的 AI 数据/模型/应用质量评估工具**

Dingo 是一个数据质量评估工具，面向 ML 从业者、数据工程师与 AI 研究者，用于评估训练数据、微调数据集以及生产中的 AI 系统。核心机制：内置 30+ 规则与 100+ 评估指标（预训练文本、SFT 3H、RAG、幻觉检测、多模态等），支持规则与 LLM 混合评估、多字段并行评估、SQL 流式处理大规模数据；通过 pip 安装，提供 CLI、Python SDK 与内置 MCP server，可用 Spark 做分布式执行。评估用 LLM 需自行配置 API key，GUI 可视化在 SaaS 版提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100+ 评估指标覆盖预训练文本、SFT 3H、RAG 五项学术指标、幻觉检测与多模态
- 规则+LLM+Agent 混合评估，30+ 内置规则与自定义注册机制
- 多源数据接入：本地文件、SQL（流式处理）、HuggingFace、S3
- 内置 MCP server（dingo serve），可接入 Cursor 等 IDE

## 适用场景

- 清洗和评估 LLM 预训练与微调数据集
- 评估 RAG 系统的检索与生成质量
- 检测生产 AI 输出中的幻觉与事实性问题

## 场景标签

`模型评测` `RAG` · 领域:评测与运维

## 证据(README 行号)

> L38: **Dingo is A Comprehensive AI Data, Model and Application Quality Evaluation Tool**, designed for ML practitioners,
> L159: Dingo provides **100+ evaluation metrics** across multiple dimensions, combining rule-based speed with LLM-based d

## 星数曲线

```mermaid
xychart-beta
    title "MigoXLab/dingo 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-18", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 769 --> 775
    line [770, 771, 772, 773, 774, 774]
```

2026-12-02 770 → 2026-12-31 774（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3c7516ae5390` · [字段定义](../../DATASET.md)*
