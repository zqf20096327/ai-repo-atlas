# Popcornnnnnnnn/wechat-mcp

⭐ 49 · Python · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/Popcornnnnnnnn/wechat-mcp) · 个人维护 · 中文 README

**本地化微信 4.x 数据 MCP 服务器：解密检索消息并接入 AI 客户端**

本地优先的微信 4.x MCP 服务器与 SQLCipher 4 解密工具，支持 macOS（4.0-4.2）与 Windows Phase 1。提供 48 个 FastMCP 工具（--core-only 为 38 个）、REST API（:8300）与 SSE 推送。功能覆盖聊天/联系人/朋友圈/收藏读取、kqueue 增量同步、FTS5+本地向量混合搜索、防撤回存档、密钥提取、媒体 OCR 与语音转文字、多账号隔离运行，以及默认关闭、带白名单与配额护栏的 iLink 发送。数据全部留在本地，不修改微信客户端。安装支持 Homebrew/uv/pip。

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

- 48 个 FastMCP 工具与 REST API，混合搜索基于 SQLite FTS5 + 本地回环向量 RRF
- 密钥提取支持 vm/lldb/shadow 扫描与 BYOK 导入
- 多账号并发隔离：独立配置、快照目录、MCP 服务器与守护进程
- 出站发送默认关闭，iLink Bot 仅白名单 1:1，含配额、熔断与审批队列

## 适用场景

- 让 Claude Desktop/Cursor 等客户端检索和查询本地微信聊天记录
- 备份导出微信聊天为 Obsidian/HTML/CSV/JSONL
- 双开微信账号分别独立同步与查询
- 对撤回消息做本地存档以便后续读取

## 场景标签

 · 领域:个人数据管理/AI 客户端工具

## 证据(README 行号)

> L11: Local-first WeChat 4.x MCP server, pure-Python SQLCipher 4 decryptor, hybrid search engine, REST API (`:8300`), and
> L36: |**MCP and REST**|48 FastMCP tools (or 38 with `--core-only`), native MCP Resources and Prompts, SSE push (`:8301`)
> L84: 3. Install with Homebrew (recommended on macOS), `uv`, or `pip`:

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `266218c9803c` · [字段定义](../../DATASET.md)*
