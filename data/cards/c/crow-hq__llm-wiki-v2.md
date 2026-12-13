# crow-hq/llm-wiki-v2

⭐ 356 · Python · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/crow-hq/llm-wiki-v2) · [官网](https://crowllmwiki.com/llm-wiki/) · 组织维护

**为文档与 agent 记忆生成可编辑的关联 Markdown 笔记库**

Python 库（PyPI 名 llmwiki2），把文档和 agent 的记忆整理成互相链接、可打开编辑的 Markdown 笔记 wiki。机制：由一个小分类器决定文档归类、合并与链接目标，LLM 仅负责撰写笔记与回答；声明相比让 LLM 决策可减少 63% 的 LLM token。每个回答引用所读笔记，文档修订/废止时建立更新弧并使用现行版本。附带 MCP server（面向 Claude Code/Codex）、网页界面与 CLI，另有基于它的桌面应用 Crow。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 小分类器负责归档决策，LLM 只写笔记与回答（声明省 63% token）
- 每个回答引用所读笔记，并读取原文最佳段落
- 附带 MCP server，支持 Claude Code 与 Codex 共享记忆
- 支持任意 provider 或经 Ollama 全本地运行，无 key 不外传数据

## 适用场景

- 把公司文档变成带引用的问答知识库
- 给 Claude Code 或自有 agent 提供跨进程共享的长期记忆
- 文档频繁修订/废止时让回答基于现行版本

## 场景标签

`Agent 记忆` `知识库管理` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L30: It's a Python library you run yourself, the base for a brain for a company, a professional practice or one person, 
> L31: tune by changing the models, the folders or how many notes an answer reads. It comes with an MCP server for Claude 
> L115: **Which models?** Any provider: OpenRouter, OpenAI, Gemini, Ollama or any OpenAI-compatible server. The default cl

## 星数曲线

```mermaid
xychart-beta
    title "crow-hq/llm-wiki-v2 星数(近 20 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-12", "2026-12-13"]
    y-axis "stars" 268 --> 364
    line [276, 295, 302, 305, 306, 307, 309, 311, 319, 326, 329, 335, 341, 347, 350, 353, 354, 355, 356, 356]
```

2026-11-14 276 → 2026-12-13 356（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `0d53e0f7c4f3` · [字段定义](../../DATASET.md)*
