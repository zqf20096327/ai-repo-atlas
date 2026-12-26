# Breeze136/dsh-kb-rag

⭐ 24 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Breeze136/dsh-kb-rag) · [官网](https://www.npmjs.com/package/dsh-kb-rag) · 个人维护

**给研究者的本地文献库 RAG：把模糊记忆定位到段落、图表与 DOI**

本地离线运行的文献检索增强系统，作为 DeepSeek Harness（DSH）插件及 MCP host 的工具集：将 PDF 文件夹或 Zotero 附件构建为本地索引（SQLite+图文件），检索混合词法与稠密表示并可加重排。每条回答附带来源期刊、年份、DOI、章节、页码与原句上下文，含原图时一并返回；kb_verify 对声明给出 matched/author_claim/mismatch/not found 四种判定。初始模型下载约 1.15 GiB，此后检索与摄取离线进行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 段级溯源：来源句、章节、页码与 DOI 一并给出，DOI 可直达原文
- kb_verify 四类声明判定（matched/author_claim/mismatch/not found）
- 混合词法+稠密检索，deep 模式加重排、引用链与相关论文
- 库内缺失时可从公共书目源检索、下载并摄取新文献

## 适用场景

- 写综述时追忆某段数值出自哪篇文献的哪一页
- 投稿前核验稿件中每个数字是测量值还是推断值
- 复用论文原图并附图注
- 审稿回复中查找支持或反驳某声明的段落

## 场景标签

`RAG` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L13: kb-rag is a local, offline-first literature retrieval-augmented generation (RAG) system.
> L16: **DSH** and any **MCP** host. Every answer reports the source publication, journal, year, DOI,
> L21: Everything runs on your machine: documents are not uploaded, retrieval does not call a model API,

## 星数曲线

```mermaid
xychart-beta
    title "Breeze136/dsh-kb-rag 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-10", "2026-12-25", "2026-12-26"]
    y-axis "stars" 20 --> 25
    line [21, 22, 23, 24, 24]
```

2026-11-27 21 → 2026-12-26 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `bf8305628cb2` · [字段定义](../../DATASET.md)*
