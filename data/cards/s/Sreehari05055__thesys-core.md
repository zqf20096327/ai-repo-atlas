# Sreehari05055/thesys-core

⭐ 208 · TypeScript · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/Sreehari05055/thesys-core) · 个人维护

**面向研究者的本地优先论文库：检索文献、PDF 问答、引文导出**

自托管的研究工作区：聚合 OpenAlex 与 arXiv 检索开放获取论文，上传 PDF 后可提问并获得带页内高亮的引用，支持跨论文比较同一论断的一致性，文献目录可导出为 BibTeX/RIS/EndNote/CSV。技术栈为 React 前端 + FastAPI 后端，RAG 管线用 docling-rs 摄取、Chroma 向量库与 BGE 嵌入/重排。提供 non-reasoning 模式仅返回原文段落不生成文本，Compare 与该模式依赖 TYPESAFE_API_KEY。Chat 需 OPENAI_API_KEY，OCR 默认关闭。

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

- non-reasoning 模式仅返回原文段落并在 PDF 中高亮，不生成任何文本
- Compare 功能将段落对分类为佐证/矛盾/中立并给出置信度
- 聚合 OpenAlex 与 arXiv 检索，引文点击跳转 PDF 对应位置
- 文献导出支持 BibTeX、RIS、EndNote、CSV 四种格式

## 适用场景

- 建立自己的论文库并对文献提问，引用可回溯到原文
- 对比多篇论文在某论断上是支持还是矛盾
- 扫描版 PDF 开启 OCR 后纳入检索
- 批量导出参考文献到引用管理工具

## 场景标签

`科研工具` `OCR` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L7: Research workspace: search open-access papers (OpenAlex and arXiv), upload PDFs, ask questions with on-page highligh
> L35: ### Reasoning mode: written answers with citations
> L73: - **RAG:** docling-rs ingest → Chroma + BGE embeddings → BGE reranker

## 星数曲线

```mermaid
xychart-beta
    title "Sreehari05055/thesys-core 星数(近 13 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-12-13", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 183 --> 210
    line [185, 186, 187, 188, 189, 190, 191, 197, 201, 205, 207, 208, 208]
```

2026-11-22 185 → 2026-12-29 208（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `551759dbcc80` · [字段定义](../../DATASET.md)*
