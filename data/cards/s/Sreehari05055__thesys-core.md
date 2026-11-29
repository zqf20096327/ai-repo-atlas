# Sreehari05055/thesys-core

⭐ 188 · TypeScript · AGPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/Sreehari05055/thesys-core) · 个人维护

**本地优先的论文研究工作台：检索、PDF问答与引用导出**

面向研究者的开源研究工作台：在 OpenAlex 与 arXiv 中搜索开放获取文献，上传 PDF 并基于文档内容问答，回答附带页内高亮引用（整段/聚焦两种模式），支持选中文本就地提问、结构化文档摘要、图表描述与定位、双论文观点对比，并导出 BibTeX/RIS/EndNote/CSV 四种书目格式。RAG 链路为 docling-rs 解析、Chroma 向量库加 BGE 嵌入与重排。Chat 需 OpenAI API key，双论文对比需 TypeSafe Jev key，OCR 默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 回答引用可点击跳转 PDF 并高亮对应段落（Full/Focused 两种粒度）
- Reader 模式选中任意文本段即可就地提问
- 双论文对比：按 claim 将检索对分为支持/矛盾/中性并附置信度
- 书目导出支持 BibTeX、RIS、EndNote、CSV 四种格式

## 适用场景

- 为我的文献库搭建可溯源引用的本地问答环境
- 在同一入口检索 OpenAlex 和 arXiv 开放获取论文
- 核查两篇论文在某项论断上是支持还是矛盾
- 把阅读过的论文批量导出为引文格式

## 场景标签

`科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L7: Research workspace: search open-access papers (OpenAlex and arXiv), upload PDFs, ask questions with on-page highligh
> L23: **Chat over your research papers.** Answers cite sources in the document. Click a citation to jump the preview. **F
> L57: - **RAG:** docling-rs ingest → Chroma + BGE embeddings → BGE reranker

## 星数曲线

```mermaid
xychart-beta
    title "Sreehari05055/thesys-core 星数(近 13 点)"
    x-axis ["2026-10-27", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-29"]
    y-axis "stars" 175 --> 189
    line [177, 178, 176, 180, 181, 182, 183, 184, 185, 186, 187, 188, 188]
```

2026-10-27 177 → 2026-11-29 188（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `41344c7075eb` · [字段定义](../../DATASET.md)*
