# crow-hq/llm-wiki-v2

⭐ 373 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/crow-hq/llm-wiki-v2) · [官网](https://crowllmwiki.com/llm-wiki/) · 组织维护

**把文档与 agent 记忆组织为可编辑 Markdown 笔记并给出带引用回答的引擎**

自托管的 Python 库（PyPI 包 llmwiki2），将文档与 AI agent 的记忆转化为相互链接的 Markdown 笔记；由小型分类器决定归档、合并与阅读顺序，LLM 仅负责撰写笔记与回答。文档修订/撤回会形成更新弧，回答基于现行版本并引用笔记；笔记间冲突时回答被要求报告各方说法。提供 MCP server（面向 Claude Code/Codex）、网页界面与 CLI，可接任意 provider 或经 Ollama 完全本地运行；remember 确认约 8 ms，崩溃恢复经 kill 测试声明零确认写入丢失。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分类器决策归档与合并，较 LLM 决策模式少 63% LLM tokens（自报数据）
- 每条回答引用笔记，文档修订形成更新弧并使用现行版本
- MCP server 支持多 agent 共享一份记忆，进程被杀后已确认记忆不丢失
- 可一键导入 Obsidian vault，无需模型调用

## 适用场景

- 为公司/团队的合同、报告、手册等文档建立可问答且带引用的知识库
- 让 Claude Code、Codex 或自有 agent 共享一份长期记忆
- 以完全本地模型运行，处理不希望外发的文档
- 替代逐次重新检索的 RAG，让知识以笔记形式持续累积修订

## 场景标签

`Agent 记忆` `知识库管理` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Turns your documents and your AI agents' memories into an LLM wiki of linked Markdown notes. You can open and edit
> L32: tune by changing the models, the folders or how many notes an answer reads. It comes with an MCP server for Claude 
> L144: **Why not RAG?** RAG answers from chunks alone, out of an index nobody reads or curates. Here every document becom

## 星数曲线

```mermaid
xychart-beta
    title "crow-hq/llm-wiki-v2 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 353 --> 374
    line [354, 355, 356, 357, 360, 361, 362, 363, 364, 365, 366, 367, 368, 372, 373, 373]
```

2026-12-04 354 → 2027-01-02 373（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `693452e641ff` · [字段定义](../../DATASET.md)*
