# Sreehari05055/thesys-core

⭐ 191 · TypeScript · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/Sreehari05055/thesys-core) · 个人维护

**面向研究者的论文检索与 PDF 问答工作区**

基于 FastAPI + React 的本地部署研究工作区：从 OpenAlex 与 arXiv 检索开放获取论文，上传 PDF 后通过 RAG（docling-rs 解析、Chroma + BGE 嵌入与重排）进行文档问答，引用可跳转 PDF 并高亮对应段落，支持整篇阅读模式选区提问、文档摘要、图表描述引用、双论文论点比对（需 TypeSafe Jev key），并导出 BibTeX/RIS/EndNote/CSV 四种引用格式。聊天依赖 OpenAI API key；OCR 默认关闭。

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

- 论文检索聚合 OpenAlex 与 arXiv 开放获取文献
- RAG 问答引用可跳转 PDF，提供 Full/Focused 两级高亮
- 双论文论点比对，标注佐证/矛盾/中性及置信度
- 引用导出支持 BibTeX、RIS、EndNote、CSV 四种格式

## 适用场景

- 为自己上传的论文 PDF 做带出处高亮的问答
- 一站式检索开放获取文献并加入个人文献库
- 按论点比较两篇论文的结论是否一致
- 导出多种格式的参考文献列表

## 场景标签

`文档问答` `科研工具` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: Research workspace: search open-access papers (OpenAlex and arXiv), upload PDFs, ask questions with on-page highligh
> L23: **Chat over your research papers.** Answers cite sources in the document. Click a citation to jump the preview. **F
> L57: - **RAG:** docling-rs ingest → Chroma + BGE embeddings → BGE reranker

## 星数曲线

```mermaid
xychart-beta
    title "Sreehari05055/thesys-core 星数(近 11 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-27", "2026-12-13", "2026-12-18", "2026-12-20"]
    y-axis "stars" 180 --> 192
    line [181, 182, 183, 184, 185, 186, 187, 188, 189, 190, 191]
```

2026-11-13 181 → 2026-12-20 191（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4e1028d8c8fd` · [字段定义](../../DATASET.md)*
