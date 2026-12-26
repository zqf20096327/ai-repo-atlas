# syiibfs-hash/cc-agent-brain

⭐ 70 · Python · MIT · 推送 2026-11-16 · [GitHub](https://github.com/syiibfs-hash/cc-agent-brain) · 个人维护 · 中文 README

**给 Claude Code 等 coding agent 加本地记忆库：捕获会话并供检索**

面向 Claude Code 的本地记忆附加组件：通过 .claude/ 下六个钩子把用户提示、助手正文与工具调用入参写入 SQLite + FTS5 文件，UserPromptSubmit 钩子在后续会话打印关键词命中；长期记忆仅在用户或 skill 执行 memory add 时写入。同一数据库可经 CLI 或 stdio MCP 服务器读取（兼容两个协议版本）。仅依赖 Python 标准库，无网络调用、无需 API key。自动捕获目前仅支持 Claude Code，Cursor/Codex 仅写入 MCP 配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQLite + FTS5 词法多路检索，RRF 融合，支持中文 bigram 分词
- 六类钩子自动捕获提示、transcript 与工具调用入参
- 记忆行带 valid_from/valid_to/supersedes 等版本化字段
- 双版本 stdio MCP 服务器（2024-11-05 与 2026-07-28）与引擎 CLI

## 适用场景

- 让 Claude Code 跨会话记住项目决策与部署经验
- 为 coding agent 建立本地化的第二大脑记忆库
- 审计记忆库中的重复、失效与悬空 supersede 记录

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5: A local memory add-on for **Claude Code**. Hooks under `.claude/` append
> L41: 2. **Retrieval is lexical multi-path FTS.** Active memories and events are

## 星数曲线

```mermaid
xychart-beta
    title "syiibfs-hash/cc-agent-brain 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 69 --> 84
    line [83, 73, 71, 70, 70]
```

2026-11-27 83 → 2026-12-26 70（-13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2fbe74aece20` · [字段定义](../../DATASET.md)*
