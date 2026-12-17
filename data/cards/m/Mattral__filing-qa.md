# Mattral/filing-qa

⭐ 111 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Mattral/filing-qa) · 个人维护

**财报问答研究原型：多模态 RAG 附数值锚定校验**

面向公开财报文档的问答研究原型，采用混合检索（dense 嵌入 + BM25 经 RRF 融合）、图表视觉描述入库、数值锚定护栏与沙箱化计算器，答案带引用。在 119 题黄金集上给出离线检索与单模型答案质量的测量结果；摄入全链路、图表抽取精度、延迟与成本未测量。定位为研究原型，未实际部署运行，Helm/Kubernetes 清单仅通过 lint 与 schema 检查。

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

- 混合检索：dense + BM25 经 RRF 融合，evidence hit@5 0.71（默认分块）
- 数值锚定护栏：标记答案中上下文未出现的数字
- 本地 profile 无 API key 运行（Ollama 嵌入与生成模型，约 33 MB）
- 各模型层（生成/视觉/嵌入/向量库）可插拔，改一行 .env 切换

## 适用场景

- 对公开财报做带引用的问答与数字核对
- 检索财务文档中的表格与图表数据
- 在本地无 API key 环境跑通完整 RAG 流程

## 场景标签

`RAG` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L3: > **A research prototype for question answering over financial filings.** Multimodal RAG with
> L58: |Some data appears only in charts|A vision LLM (GPT-4o / Gemini / Qwen2-VL / local vLLM) describes each chart image
> L117: *Every model-facing layer (text generation, vision, embeddings, vector store) is independently pluggable. Switch v

## 星数曲线

```mermaid
xychart-beta
    title "Mattral/filing-qa 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 90 --> 110
    line [91, 92, 93, 98, 99, 104, 109, 109]
```

2026-11-18 91 → 2026-12-17 109（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0bb846938d8d` · [字段定义](../../DATASET.md)*
