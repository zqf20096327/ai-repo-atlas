# Breeze136/dsh-kb-rag

⭐ 24 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Breeze136/dsh-kb-rag) · [官网](https://www.npmjs.com/package/dsh-kb-rag) · 个人维护

**面向科研者的本地文献 RAG 插件：模糊记忆定位到段落/图表并溯源**

作为 DeepSeek Harness（DSH）插件与 MCP 服务运行：把 PDF 文件夹或 Zotero 库在本地建立可检索索引（SQLite+图注），检索采用词法+稠密混合表示并带重排序，模型基于检索段落生成回答。每条回答附来源论文、期刊、年份、DOI、章节与 PDF 页码及源句；kb_verify 对数值声明给出 matched/author claim/mismatch/not found 四种判定；kb_web/kb_fetch/kb_ingest 支持库外补文献。检索不调用模型 API，文档不上传，初始模型下载约 1.15 GiB。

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

- 回答带 DOI、章节、PDF 页码与源句的段落级溯源
- kb_verify 四值声明核验（matched/author claim/mismatch/not found）
- 混合检索（词法+稠密）+重排序，全部本地运行，文档不上传
- 图注检索返回原始图像，库外文献自动发现-下载-入库

## 适用场景

- 写综述时把模糊记忆的数字定位到具体论文、页码和源句
- 投稿前核验稿中每个数值是原文测量还是作者推断
- 回复审稿意见时找支持或反驳某声明的原文段落
- 复用论文原始图片并获取其图注

## 场景标签

`RAG` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L13: kb-rag is a local, offline-first literature retrieval-augmented generation (RAG) system.
> L16: **DSH** and any **MCP** host. Every answer reports the source publication, journal, year, DOI,
> L64: - **Claim verification**: every answer keeps the source sentence it is based on; a separate check returns one of fo

## 星数曲线

```mermaid
xychart-beta
    title "Breeze136/dsh-kb-rag 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-03", "2026-12-10", "2026-12-25"]
    y-axis "stars" 20 --> 25
    line [22, 21, 22, 23, 24]
```

2026-11-26 22 → 2026-12-25 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1f7985be2d32` · [字段定义](../../DATASET.md)*
