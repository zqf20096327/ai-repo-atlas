# MohammadAli-14/Hidayah-AI

⭐ 12 · Python · 推送 2026-12-06 · [GitHub](https://github.com/MohammadAli-14/Hidayah-AI) · [官网](https://hidayah-ai.streamlit.app/) · 个人维护

**面向伊斯兰研究者的多语言经学问答与研究助手**

基于 Streamlit 的多语言伊斯兰研究助手：三语古兰经展示（阿拉伯文两种字体配英译与乌尔都译）、同步诵读音频播放器、30 天诵读进度追踪。Scholar AI 通过意图路由将问题分为经文查询、学术研究或 PDF 分析，结合 FAISS 向量检索已上传的 Tafsir/Fiqh PDF、Tavily 网络搜索与多个经学 API 生成回答；每节经文附 Tafsir 与分级 Hadith，与 AI 摘要分开展示。运行需配置 Gemini 与 Tavily API key；声明仅作学习研究辅助，教法裁决需咨询学者。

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

- 意图路由 Q&A：经文查询、学术研究、PDF 分析三类
- FAISS 向量检索上传的 Tafsir/Fiqh PDF（RAG）
- 三语 Mushaf 展示与同步诵读音频播放器
- Tafsir 与分级 Hadith 与 AI 摘要分开展示的认识论护栏

## 适用场景

- 查阅古兰经经文的三语对照与诵读音频
- 上传 Tafsir/Fiqh 文档后做摘要与问答
- 结合网络检索做伊斯兰学术问题研究

## 场景标签

`RAG` `文档问答` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L13: - **Scholar AI + PDF RAG:** Intent-routed Q&A grounded in Quranic verses, uploaded Tafsir/Fiqh PDFs (FAISS), and Ta
> L30: |`agents/scholar.py`|Response generation grounded in retrieved verses, PDF chunks, and search results|
> L3: Multilingual Islamic research assistant built with Streamlit, Google Gemini, FAISS vector search over uploaded PDFs,

## 星数曲线

```mermaid
xychart-beta
    title "MohammadAli-14/Hidayah-AI 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-10"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-06 12 → 2026-12-10 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `4d79518a9510` · [字段定义](../../DATASET.md)*
