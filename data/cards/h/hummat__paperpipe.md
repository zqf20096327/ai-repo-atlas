# hummat/paperpipe

⭐ 39 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/hummat/paperpipe) · [官网](https://hummat.github.io/paperpipe/) · 个人维护

**为编码 Agent 提供论文公式与上下文的本地文献数据库**

paperpipe 通过 CLI 维护本地论文库，存储 PDF、LaTeX 源码、提取的公式、面向实现的摘要与 TL;DR，并支持全文检索（FTS5/BM25）与跨论文 RAG 问答（需 PaperQA2 或 LEANN）。它面向需要在实现论文时核对公式、避免编码 Agent 编造细节的开发者，通过 skill 与 MCP server 接入 Claude Code、Codex、Gemini CLI 等编码 Agent，使 Agent 可调用检索工具获取论文片段并对照公式验证代码。安装依赖 Python 生态（uv/pip），备份功能支持数据库迁移与 PDF 压缩。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地论文库存储 PDF、LaTeX 源码、公式、摘要与图表
- 通过 MCP server 与 skill 接入 Claude Code/Codex/Gemini CLI
- FTS5/BM25 全文检索无需 LLM，跨论文 RAG 问答可选 PaperQA2/LEANN
- tar 备份含索引，迁移后无需重新嵌入

## 适用场景

- 实现论文方法时让 Agent 对照公式逐符号验证代码
- 建立可检索、可备份迁移的个人论文库
- 通过 RAG 向多篇论文提问获取带引用的回答

## 场景标签

`RAG` `科研工具` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L7: **The solution:** paperpipe maintains a local paper database with PDFs, LaTeX source (when available), extracted equ
> L237: paperpipe is designed to work with coding agents. Install the skill and MCP servers:
> L248: - Call MCP tools like `retrieve_chunks` for RAG retrieval

## 星数曲线

```mermaid
xychart-beta
    title "hummat/paperpipe 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-12", "2026-11-20", "2026-12-06"]
    y-axis "stars" 37 --> 41
    line [39, 40, 38, 39, 39]
```

2026-11-06 39 → 2026-12-06 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `cc5ea0299f22` · [字段定义](../../DATASET.md)*
