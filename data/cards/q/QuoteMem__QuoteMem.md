# QuoteMem/QuoteMem

⭐ 84 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/QuoteMem/QuoteMem) · [官网](https://quotemem.github.io/QuoteMem/) · 组织维护 · 中文 README

**为 AI agent 提供本地长期记忆的 MCP 服务器**

以本地 MCP 服务器形式为 Claude Code、Codex、Cursor 等多种 agent 工具提供共享的长期记忆：每条记忆附带其来源原文的字节区间引用，事实更新保留旧版本并链接新条目，遗忘操作写入墓碑并可检查残留提及。控制台支持查看活跃 agent、手动增改记忆、导入 ChatGPT/Claude/Telegram 聊天记录、合并/拆分人物卡片，并有 Memory web 可视化与基于 OpenStreetMap 数据构建的 Parallel City 场景。需 Node.js 20.3+ 与 uv，或使用 Python 3.12 运行独立 HTTP 服务，另提供 Windows/macOS 桌面应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每条记忆保留来源引用（byte-range quote），可回溯原文上下文
- 记忆更新保留历史版本，遗忘操作留墓碑记录
- 多 agent 工具共享同一本地记忆库，数据存储在本机
- 支持导入 ChatGPT/Claude/Telegram 聊天导出及自定义 JSON/CSV

## 适用场景

- 让多个 AI 编码/对话工具共享一份跨会话的长期记忆
- 需要审计记忆来源、查看历史版本的个人知识管理
- 按需遗忘特定事实并核查其残留引用

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14:  One local, long-term memory for Claude Code, Codex, Cursor and your other AI tools.
> L116:  Conversation, extraction with a byte-range quote, review against the nearby memories, memory with versions, then 
> L149: Claude Code · Codex CLI · Cursor · Gemini CLI · Cline · goose · OpenCode ·

## 星数曲线

```mermaid
xychart-beta
    title "QuoteMem/QuoteMem 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 10 --> 90
    line [16, 24, 31, 32, 29, 28, 38, 43, 46, 58, 73, 84, 84]
```

2026-12-03 16 → 2026-12-29 84（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f6d880d67f7a` · [字段定义](../../DATASET.md)*
