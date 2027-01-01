# krouter-memory/KRouter

⭐ 84 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/krouter-memory/KRouter) · [官网](https://krouter-memory.github.io/KRouter/) · 个人维护 · 中文 README

**为编码 agent 提供本地纯 Markdown 记忆的 MCP 服务器**

KRouter Memory v4.0 是一个完全离线、无需 API key 的持久化记忆与 MCP 服务器，面向 Claude Code、Codex、Cursor、Claude Desktop 等编码 agent 与 MCP 客户端。记忆以用户自有 Git/Obsidian 中的纯 Markdown 存储，写入阶段零 LLM token，读取判断由本地 KRouter-Gate-2B（Gemma 底座 + LoRA GGUF，经 llama-server 回环运行）完成；每条回答引用来源页，无内容时拒绝回答而非猜测，支持中英双语与已废弃规则隐藏。提供 Python SDK，维护者自述为早期个人项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 纯 Markdown + SQLite FTS5 本地存储，写入零 LLM token，数据留在本机
- 本地 KRouter-Gate-2B 判断（llama-server 回环运行），无 gate 时回退内置词法核心
- 实体隔离与 superseded 规则正文默认隐藏，回答引用来源页
- 一条命令接入 Claude Code/Codex/Cursor/Claude Desktop 及任意 MCP 客户端

## 适用场景

- 让编码 agent 记住项目规则与偏好并按现行规则回答
- 在离线/内网环境中为 agent 提供持久记忆
- 用 Git/Obsidian 管理可审计、可版本化的 agent 记忆库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: **KRouter v4.0** is a single-architecture, **100% offline, zero-API-key** persistent memory and MCP server for **Cla
> L40: - **Hardware note:** `krouter gate enable-2b` downloads the `~2.9 GB` `gemma-4-E2B-it-Q4_K_M.gguf` base model + `92
> L75: *SDKs & extensions:* Python (`pip install krouter-memory`), JS/TS SDK & 7 agent frameworks (`docs/FRAMEWORKS.md`) ·

## 星数曲线

```mermaid
xychart-beta
    title "krouter-memory/KRouter 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 82 --> 85
    line [83, 84]
```

2026-12-31 83 → 2027-01-01 84（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `bc2b1e2b2e7b` · [字段定义](../../DATASET.md)*
