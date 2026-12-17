# kiycoh/silica-core

⭐ 71 · Python · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/kiycoh/silica-core) · [官网](silica-agent.dev) · 个人维护

**为编码 agent 提供本地文件检索的 MCP 工具集**

本地检索引擎：对一个根目录下的 markdown、代码、PDF 与 office 文件建索引，以 MCP 工具（silica_search/read/files/code_pack/write_note）或输出相同 JSON 的 shell 命令，向 Claude Code、Cursor 等客户端提供带路径、章节、行号与 coverage/terms_absent 判据的检索结果，模型循环由宿主 harness 负责。默认 BM25 词法检索，可选 model2vec 稠密向量（无 torch/GPU）；支持 frontmatter 属性过滤、扫描版 PDF 转换与 Obsidian 连接。无 API key、无网络依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个 MCP 工具/CLI：files、search、read、code_pack、write_note
- 默认 BM25，可选 model2vec 稠密检索，无需 GPU 与网络
- coverage/terms_absent/matched_terms 字段供 harness 判断是否无答案
- frontmatter 属性过滤与 PDF/office 转 markdown 笔记

## 适用场景

- 给 Claude Code 等编码 agent 接入本仓库/文档夹的检索能力
- 对持续增长的论文或文档文件夹做带页码出处的检索
- 按 frontmatter 属性筛选合同、笔记等结构化 markdown 文档

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L10: Silica indexes the markdown, code, PDFs and office files under one root and
> L11: serves them to Claude Code, Cursor, Hermes, Codex, OpenCode and every other popular harness, as MCP tools or as she
> L13: to judge it by. The harness owns the loop.

## 星数曲线

```mermaid
xychart-beta
    title "kiycoh/silica-core 星数(近 3 点)"
    x-axis ["2026-11-18", "2026-12-12", "2026-12-17"]
    y-axis "stars" 69 --> 72
    line [70, 71, 71]
```

2026-11-18 70 → 2026-12-17 71（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `4271a1314c7e` · [字段定义](../../DATASET.md)*
