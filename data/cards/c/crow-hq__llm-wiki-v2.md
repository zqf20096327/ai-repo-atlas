# crow-hq/llm-wiki-v2

⭐ 361 · Python · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/crow-hq/llm-wiki-v2) · [官网](https://crowllmwiki.com/llm-wiki/) · 组织维护

**把文档与 agent 记忆整理成可编辑 Markdown 笔记的本地 wiki 引擎**

一个自托管的 Python 库（PyPI 包 llmwiki2），将文档和 AI agent 的记忆转成互相链接、可人工打开编辑的 Markdown 笔记 wiki。核心机制是小分类器决定归档位置与合并对象，LLM 仅负责撰写笔记与回答；文档修订/废止时建立更新链并使用现行版本。提供 MCP server（面向 Claude Code/Codex）、CLI、网页界面及桌面应用 Crow。回答引用笔记来源，可完全本地运行。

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

- 小分类器做归档决策，LLM 只写笔记与回答（自称省 63% LLM token）
- 磁盘日志持久化：进程被杀不丢失已确认的记忆，写入约 8 ms 返回
- 支持文档修订/替换/废止的更新链，回答使用现行版本
- 提供 MCP server、CLI、网页界面与桌面应用 Crow

## 适用场景

- 把公司/团队文档建成可引用出处的知识 wiki
- 为 Claude Code、Codex 或自有 agent 提供共享长期记忆
- 在无网络、无 API key 的本地环境运行文档问答
- 机器人记忆跨进程持久化（预览）

## 场景标签

`Agent 记忆` `文档问答` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L30: It's a Python library you run yourself, the base for a brain for a company, a professional practice or one person, 
> L31: tune by changing the models, the folders or how many notes an answer reads. It comes with an MCP server for Claude 
> L92: Your documents and your agents' memories become one wiki of Markdown notes, filed into folders, linked, and cited i

## 星数曲线

```mermaid
xychart-beta
    title "crow-hq/llm-wiki-v2 星数(近 18 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 301 --> 366
    line [306, 307, 309, 311, 319, 326, 329, 335, 341, 347, 350, 353, 354, 355, 356, 357, 360, 361]
```

2026-11-20 306 → 2026-12-19 361（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `d5cd92aa2bbd` · [字段定义](../../DATASET.md)*
