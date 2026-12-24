# esahin99/german-bureaucracy-rag

⭐ 3 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/esahin99/german-bureaucracy-rag) · [官网](https://esahin99-german-bureaucracy-rag-appstreamlit-app-ku4rhj.streamlit.app) · 个人维护

**面向德国新移民的德官僚事务多语 RAG 问答助手**

用 RAG 回答德国签证、住址登记（Anmeldung）与税务问题，仅从官方来源检索，答案支持英语和土耳其语，每条陈述带精确到原文段落的引用。检索用 multilingual-e5 嵌入 + BM25 混合检索（RRF 融合），可选交叉编码器重排与查询翻译；生成端用 Claude 的 API 级引用机制。附 35 题双语评测集（段落级 Hit@k/MRR），Streamlit 应用支持自动索引、答案缓存与每人限题，单次回答约 $0.04 API 成本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- multilingual-e5 嵌入 + BM25 + RRF 混合检索，可选重排与查询翻译
- Claude API 级引用返回精确原文段落
- 35 题双语评测集，段落级 Hit@k 与 MRR 评分
- 可替换组件设计，测试与 CI 无需 API key 与网络

## 适用场景

- 在德国的新移民用母语查询签证/登记/税务流程
- 要求每条回答都能溯源到官方原文的问答
- 参考其评测方法对比不同检索配置的效果

## 场景标签

`RAG` `文档问答` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L8: Ask questions about **German visas, address registration (Anmeldung) and taxes** in
> L44: Under the hood it is a retrieval-augmented generation (RAG) system built and measured
> L47: - **Multilingual retrieval:** `multilingual-e5` embeddings put English, Turkish and German in one vector space, so 

## 星数曲线

```mermaid
xychart-beta
    title "esahin99/german-bureaucracy-rag 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `1fc0e9966c74` · [字段定义](../../DATASET.md)*
