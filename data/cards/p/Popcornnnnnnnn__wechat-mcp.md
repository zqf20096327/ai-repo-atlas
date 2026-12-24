# Popcornnnnnnnn/wechat-mcp

⭐ 49 · Python · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/Popcornnnnnnnn/wechat-mcp) · 个人维护 · 中文 README

**把微信聊天记录解密并暴露给 AI Agent 的本地 MCP 服务器**

面向 macOS（微信 4.0/4.1/4.2）与 Windows 第一阶段的本地优先工具集：纯 Python 解密 SQLCipher 4 数据库，持续增量同步消息、联系人、朋友圈与收藏，提供 SQLite FTS5 加本地向量嵌入的混合检索、REST API（:8300）、48/38 个 FastMCP 工具，以及带白名单、配额与熔断的 iLink 一对一发送桥。多账号隔离运行，密钥与导出全部留本地。安装走 Homebrew/uv/pip，密钥提取在锁定 SIP 的 Mac 上需用 Shadow Bootstrap 或 BYOK 路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 48 个 FastMCP 工具（--core-only 时 38 个），含 MCP Resources 与 Prompts
- SQLite FTS5 + 本地回环 Ollama/OpenAI 向量 RRF 混合搜索
- 双账号并发隔离：独立配置、快照目录、命名 MCP 服务器与守护进程
- 默认关闭的外发通道：iLink Bot + 草稿暂存，白名单/配额/熔断防护

## 适用场景

- 让 Claude Code 或 Cursor 通过 MCP 查询与检索本地微信聊天记录
- 在消息被撤回前留存并在工具内恢复阅读位置
- 把聊天/朋友圈导出为 Obsidian、HTML、CSV 或 JSONL
- 同时运行两个微信账号并保持存储与索引隔离

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L11: Local-first WeChat 4.x MCP server, pure-Python SQLCipher 4 decryptor, hybrid search engine, REST API (`:8300`), and
> L36: |**MCP and REST**|48 FastMCP tools (or 38 with `--core-only`), native MCP Resources and Prompts, SSE push (`:8301`)
> L34: |**Sync, search, and exports**|Continuous `kqueue` incremental sync (`sync --watch`), macOS LaunchAgent (`daemon`),

## 星数曲线

```mermaid
xychart-beta
    title "Popcornnnnnnnn/wechat-mcp 星数(近 11 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 29 --> 50
    line [30, 37, 38, 39, 40, 41, 43, 45, 47, 49, 49]
```

2026-12-09 30 → 2026-12-24 49（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1963fd7819f1` · [字段定义](../../DATASET.md)*
