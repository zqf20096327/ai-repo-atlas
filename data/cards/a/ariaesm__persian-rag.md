# ariaesm/persian-rag

⭐ 3 · Python · MIT · 推送 2026-11-22 · [GitHub](https://github.com/ariaesm/persian-rag) · 个人维护

**为波斯语文档提供带引用出处的 RAG 问答库**

面向波斯语文本的检索增强生成工具：从零实现的波斯语规范化器处理阿拉伯/波斯码位混用、ZWNJ（نیم‌فاصله）三种写法、附加符号与三套数字系统，配波斯语感知的分词器与轻量词干提取器；检索为从零实现的 BM25 与稠密向量（离线 HashingEmbedder 或 OpenAI 兼容 embedding）经 RRF 融合的混合检索；回答由 OpenAI 兼容聊天客户端生成，强制 [1][2] 编号引用，文档不支持时输出 «نمی‌دانم»。依赖仅标准库与 numpy，提供 ingest/search/ask/normalize/eval 五个 CLI 命令及评测（Recall@k、MRR）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从零实现的波斯语规范化器：字母、ZWNJ、附加符号、数字统一与 NFKC 折叠
- BM25 + 稠密检索 + RRF 混合融合，含离线 HashingEmbedder
- 带编号引用的落地回答，文档无依据时输出 «نمی‌دانم»
- eval 命令输出带/不带规范化的 Recall@k 与 MRR 对比

## 适用场景

- 对我自己的波斯语 PDF/文本资料做带引用的问答
- 排查波斯语搜索因字形混用而漏检的问题
- 对比规范化开关对波斯语检索指标的影响
- 用本地 Ollama 模型在无 API key 环境下运行问答

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: **Retrieval-Augmented Generation for Persian (Farsi) text.** Ask questions about your own
> L9: numbered citations — and a firm «نمی‌دانم» ("I don't know") when the documents don't say.
> L53: - **Retrievers**: BM25 implemented from scratch; dense retrieval behind an `Embedder`

## 星数曲线

```mermaid
xychart-beta
    title "ariaesm/persian-rag 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ebf4b4509a34` · [字段定义](../../DATASET.md)*
