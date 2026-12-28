# crow-hq/llm-wiki-v2

⭐ 368 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/crow-hq/llm-wiki-v2) · [官网](https://crowllmwiki.com/llm-wiki/) · 组织维护

**把文档与 Agent 记忆整理成可编辑的链接 Markdown 笔记库**

一个自托管的 Python 库：把公司/个人文档和 AI Agent 的记忆归档为互相链接的 Markdown 笔记，每个回答都引用对应笔记。关键机制是用一个小分类器决定文档归入哪个文件夹、合并进哪条笔记，LLM 只负责撰写，自称比让 LLM 全程决策省 63% 归档 token。自带 MCP server（面向 Claude Code 与 Codex）、网页界面与 CLI，可在任意 provider 或完全本地（Ollama）运行。另提供基于该库的桌面应用 Crow。限制：回答读取最多 8 条笔记及原文段落，长文档下单次回答成本较高，需自行校准参数。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 小分类器决策归档、LLM 仅写作，归档 token 减少 63%
- MCP server 让 Claude Code/Codex/自有 Agent 共享一份记忆，确认写入落盘日志，进程被杀不丢失
- 文档修订/撤回时建立 update arc，回答使用现行版本
- 支持完全本地运行（Ollama），数据不出本机

## 适用场景

- 把公司合同、手册、邮件等文档建成可引用作答的知识库
- 为 Claude Code、Codex 或自有 Agent 提供跨项目长期记忆
- 把 Obsidian vault 一条命令同步为笔记库
- 机器人场景下让记忆在进程重启后延续

## 场景标签

`Agent 记忆` `知识库管理` `RAG` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L30: It's a Python library you run yourself, the base for a brain for a company, a professional practice or one person, 
> L31: tune by changing the models, the folders or how many notes an answer reads. It comes with an MCP server for Claude 
> L112: answer. A small classifier takes the decisions (where each thing goes, which note it merges into, what it links to

## 星数曲线

```mermaid
xychart-beta
    title "crow-hq/llm-wiki-v2 星数(近 18 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 339 --> 370
    line [341, 347, 350, 353, 354, 355, 356, 357, 360, 361, 362, 363, 364, 365, 366, 367, 368, 368]
```

2026-11-29 341 → 2026-12-28 368（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `ae66be3e4944` · [字段定义](../../DATASET.md)*
