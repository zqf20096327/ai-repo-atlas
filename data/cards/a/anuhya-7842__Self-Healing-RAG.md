# anuhya-7842/Self-Healing-RAG

⭐ 12 · Python · 推送 2026-11-05 · [GitHub](https://github.com/anuhya-7842/Self-Healing-RAG) · [官网](https://anuhya-self-healing-rag.streamlit.app) · 个人维护

**PDF 问答的 RAG 应用：回答经校验自动重试**

基于 Streamlit 的 PDF 问答应用：用户上传 PDF 后自动抽取文本、分块并用 Sentence Transformers 生成嵌入，存入 ChromaDB 向量库；提问时检索相关片段，由 Google Gemini 生成回答。内置自愈工作流（LangGraph 编排）：一个校验环节检查回答是否被检索上下文支持，不通过则自动重试，全部失败时返回兜底回复。需配置 Gemini API key，依赖网络下载嵌入模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LangGraph 编排的自愈工作流：回答校验失败自动重试
- 上传 PDF 自动构建 ChromaDB 向量库
- 校验全部失败时返回兜底响应
- Streamlit 交互式 Web 界面

## 适用场景

- 针对单个 PDF 文档提问并得到有依据的回答
- 学习 RAG 与 LangGraph 工作流编排的实现方式
- 需要回答可校验、不支持的回答自动重试的文档问答

## 场景标签

`文档问答` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: AI-powered PDF question answering system with self-healing Retrieval-Augmented Generation (RAG). Users can upload PD
> L14: - Self-healing workflow with answer validation
> L134: 9. A critic validates whether the answer is supported by the retrieved context.

## 星数曲线

```mermaid
xychart-beta
    title "anuhya-7842/Self-Healing-RAG 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2027-01-01 12 → 2027-01-02 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b00aa41fc8cb` · [字段定义](../../DATASET.md)*
