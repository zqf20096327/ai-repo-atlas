# 2233admin/obsidian-llm-wiki

⭐ 39 · TypeScript · GPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/2233admin/obsidian-llm-wiki) · [官网](https://github.com/2233admin/obsidian-llm-wiki/wiki) · 个人维护 · 中文 README

**把 Markdown 知识库编译为 MCP 服务，供 agent 主机检索引用**

LLM Wiki 将团队原始资料目录（raw/）编译为 Obsidian wiki：生成摘要、概念页、反链与矛盾报告，知识经 review/promote 流程进入决策与 runbook。以 MCP server 形式向 Claude Code、Codex CLI、OpenCode、Gemini CLI 等 agent 主机提供带引用的问答与检索；检索默认关键词（Postgres 全文+trigram，无需 embedding），可选 Ollama 或 OpenAI 兼容 embedding 端点升级为语义召回。需 Node.js 20.18.1+；Obsidian 插件经 BRAT 安装，dry-run 编译无需 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- capture→compile→ask→file→review→promote 的知识流水线
- MCP server 支持 Claude Code/Codex/OpenCode/Gemini CLI 等任意 stdio MCP 主机
- 零配置关键词召回，可选 Ollama bge-m3 或 OpenAI 兼容端点做语义召回
- 含 Linear 风格本地项目管理层与 Canvas/Bases 导出

## 适用场景

- 让 Claude Code 等编码 agent 基于团队笔记带引用回答问题
- 把论文、会议纪要、repo 发现沉淀为可审查的团队知识库
- 通过 Git/PR 流程治理 AI 产出的草稿知识
- 本地保存的媒体与网页内容转写为可检索的 Markdown 记忆

## 场景标签

`知识库管理` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L27: It is not an AI companion. It is a reviewed team memory compiler. Obsidian is the IDE, Git/Gitea review is the ledg
> L29: Inspired by Andrej Karpathy's LLM Wiki. Markdown is the source of truth; the compiler turns structure into a graph;
> L113: Anything else speaking stdio MCP transport should work: the server is one `node .../mcp-server/bundle.js` command 

## 星数曲线

```mermaid
xychart-beta
    title "2233admin/obsidian-llm-wiki 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-26", "2026-12-07"]
    y-axis "stars" 35 --> 40
    line [36, 38, 39, 39]
```

2026-11-07 36 → 2026-12-07 39（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `97fa4600c16b` · [字段定义](../../DATASET.md)*
