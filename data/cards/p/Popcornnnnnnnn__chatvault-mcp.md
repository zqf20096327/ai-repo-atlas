# Popcornnnnnnnn/chatvault-mcp

⭐ 586 · Python · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/Popcornnnnnnnn/chatvault-mcp) · 个人维护 · 中文 README

**把桌面聊天 4.x 本地记录以 MCP 工具提供给 AI 查询**

读取本机桌面聊天客户端 4.x 的 SQLCipher 4 数据库，同步为本地可读副本并提供搜索、索引与检索，通过 MCP（50/40 个工具，支持 stdio/HTTP/SSE）、REST API 与 CLI 暴露给 Claude Code、Codex、Cursor 等 AI 客户端。默认只读，取钥前不接触客户端进程，无遥测；语义搜索依赖本机 Ollama 生成向量。主要支持 macOS，Windows/Linux 处于测试阶段，发送消息等写操作需单独开启。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本机完成索引与搜索，SQLCipher 4 纯 Python 读取，无遥测
- MCP 服务默认 50 个工具（--core-only 40 个），支持 stdio、HTTP、SSE
- 语义搜索向量由本机 Ollama 或兼容服务生成
- 多账号隔离：独立配置、密钥、同步守护与 MCP 服务实例

## 适用场景

- 让 AI 从聊天记录里找原话、整理群聊结论
- 汇总未读消息和答应过还没做的事项
- 导出会话为 Obsidian/HTML/CSV/JSONL 离线查阅

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L9: **让 Claude、Codex 或 Cursor 从你的聊天记录里找原话、整理群聊、列出待办。**
> L87:     "chatvault": { "command": "chatvault-mcp", "args": ["mcp", "--transport", "stdio", "--read-only", "--toolsets",
> L287: ChatVault 先使用本机密钥读取客户端的本地 SQLCipher 4 数据库，同步成本机的可读副本，再在副本上搜索和建立索引，最后通过 MCP、REST 或命令行提供给你。读取使用内置的纯 Python SQLCipher

## 星数曲线

```mermaid
xychart-beta
    title "Popcornnnnnnnn/chatvault-mcp 星数(近 7 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 39 --> 627
    line [88, 102, 175, 535, 559, 578, 578]
```

2026-12-26 88 → 2027-01-02 578（+490）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `40ef2d380e84` · [字段定义](../../DATASET.md)*
