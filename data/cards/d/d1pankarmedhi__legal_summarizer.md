# d1pankarmedhi/legal_summarizer

⭐ 24 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/d1pankarmedhi/legal_summarizer) · 个人维护

**给法律从业者的合同条款 RAG 摘要工具，带精确引用**

ClauseSense 是一个全栈 RAG 应用：上传合同 PDF（≤25MB、≤200页）后解析编号章节结构，按章节分块并做 BM25+Qdrant 向量混合检索，对流式生成所选条款的通俗英文摘要，并附带确定性的章节/页码引用。LLM 可切换：OpenAI 兼容 API、本地 Ollama 或零密钥的抽取式回退。后端 FastAPI，前端 React 19+Vite，Docker Compose 一键部署；PDF 文本层不足时可选 Tesseract OCR 回退。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 先解析章节结构再分块，chunk 不跨章节边界以支撑可信引用
- BM25 与 Qdrant 向量检索的归一化分数融合与章节级多样性
- 引用由检索元数据确定性附加，不由 LLM 生成
- LLM 可插拔且可选：API、本地 Ollama 或无密钥抽取式回退

## 适用场景

- 上传服务协议，逐条生成带页码引用的条款摘要
- 离线/无 API key 环境下运行抽取式合同审阅
- 作为端到端 RAG 系统的学习参考实现

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L14:  Drop in a contract. Pick the clauses you care about. Get plain-English summaries streamed live with citations to t
> L28: This project demonstrates a practical, end-to-end **Retrieval-Augmented Generation (RAG)** system for one focused t
> L36: - **Make the LLM swappable and optional.** The same backend talks to OpenAI-compatible APIs, a local Ollama instanc

## 星数曲线

```mermaid
xychart-beta
    title "d1pankarmedhi/legal_summarizer 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-31"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-12-26 24 → 2026-12-31 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `b72ebc7b7ff9` · [字段定义](../../DATASET.md)*
