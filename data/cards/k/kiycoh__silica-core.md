# kiycoh/silica-core

⭐ 73 · Python · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/kiycoh/silica-core) · [官网](silica-agent.dev) · 个人维护

**为编码 agent 提供本地检索的 MCP 工具集，无模型参与**

对单个根目录下的 markdown、代码、PDF 和 office 文件建立索引，通过 MCP 工具或 shell 命令向 Claude Code、Cursor 等编码 agent 提供 files、search、read、code_pack、write_note 五个工具；返回命中路径、章节、行号及 coverage、terms_absent 等量化信号，由 harness 自行决定后续动作。默认 BM25 词法检索，可选加装 model2vec 稠密向量（无需 torch 与 GPU）；扫描件转换依赖 MinerU。也可作为 Python 库以 Engine API 调用。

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

- 五个 MCP 工具：files/search/read/code_pack/write_note，命中带路径、页码、行号
- coverage、terms_absent、matched_terms 字段量化结果可信度，无命中时明确说 no
- BM25 词法索引无需模型、API key 和网络；可选稠密检索同样无 torch/GPU
- 按 frontmatter 属性过滤与排序笔记，支持 wikilink 值与 Obsidian 连接

## 适用场景

- 让 Claude Code/Codex 等编码 agent 在仓库中检索代码与文档
- 对不断增长的论文/文档文件夹做带出处定位的问答检索
- 扫描版 PDF 与 office 文件转换为笔记后纳入同一索引
- 在 Obsidian 库中按 frontmatter 属性筛选并检索笔记

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L10: Silica indexes the markdown, code, PDFs and office files under one root and
> L11: serves them to Claude Code, Cursor, Hermes, Codex, OpenCode and every other popular harness, as MCP tools or as she
> L13: to judge it by. The harness owns the loop.

## 星数曲线

```mermaid
xychart-beta
    title "kiycoh/silica-core 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-12", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 69 --> 74
    line [70, 71, 72, 73, 73]
```

2026-12-02 70 → 2026-12-31 73（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `46f605ecdd6b` · [字段定义](../../DATASET.md)*
