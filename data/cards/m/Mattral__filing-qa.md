# Mattral/filing-qa

⭐ 111 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Mattral/filing-qa) · 个人维护

**面向财报文档问答的多模态 RAG 研究原型**

一个针对财务文件（filing）问答的研究原型：混合检索用稠密向量与 BM25 经 RRF 融合，接入视觉 LLM 在摄取阶段描述图表，含数值接地检查（标记回答中上下文没有的数字）、沙箱化计算器与带引用的回答。提供 FastAPI REST 接口、Docker Compose 部署与 Helm/K8s 配置。在 119 题黄金集上有检索与单模型回答质量的离线测量；README 明确标注它从未作为真实部署运行，图表抽取、护栏等部分已实现但未评估。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 混合 RRF 检索（dense + BM25），黄金集 evidence hit@5 0.71
- 数值接地护栏：标记回答中来源不包含的数字
- 每层（生成/视觉/嵌入/向量库）可插拔，改一行 .env 切换
- PII 可选脱敏与沙箱化 Program-of-Thought 计算器

## 适用场景

- 对公开财报做带引用的问答与数字核算
- 在本地用免费模型跑通一份 RAG 管线做研究
- 评估不同检索策略与嵌入在财务文档上的表现

## 场景标签

`文档问答` `RAG` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L3: > **A research prototype for question answering over financial filings.** Multimodal RAG with
> L58: |Some data appears only in charts|A vision LLM (GPT-4o / Gemini / Qwen2-VL / local vLLM) describes each chart image
> L117: *Every model-facing layer (text generation, vision, embeddings, vector store) is independently pluggable. Switch v

## 星数曲线

```mermaid
xychart-beta
    title "Mattral/filing-qa 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 89 --> 113
    line [91, 92, 93, 98, 99, 104, 109, 111]
```

2026-11-19 91 → 2026-12-18 111（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `627066ada8f9` · [字段定义](../../DATASET.md)*
