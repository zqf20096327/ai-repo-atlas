# Popcornnnnnnnn/chatvault-mcp

⭐ 559 · Python · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/Popcornnnnnnnn/chatvault-mcp) · 个人维护 · 中文 README

**为桌面聊天 4.x 本地记录提供 MCP 检索与搜索的工具**

非官方工具，为本机桌面聊天客户端 4.x 的 SQLCipher 4 本地数据库建立可读副本并索引，通过 MCP（默认 50 个工具，支持 stdio/HTTP/SSE）、REST API 与 CLI 提供搜索、时间线、未读整理、图片/语音/文件内容提取、导出（Obsidian/HTML/CSV/JSONL）等能力。数据留在本机，默认只读、无遥测；发送消息、防撤回等写功能需显式开启。主要支持 macOS，Windows/Linux 处于测试阶段。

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

- 读取本地 SQLCipher 4 数据库，索引与搜索在本机完成，无遥测，默认只读
- 提供 50/40 个 MCP 工具，支持 stdio、HTTP、SSE，另有 REST API 与 CLI
- 支持全局搜索、语义搜索（可由本机 Ollama 生成向量）、图片 OCR 与语音转写
- 多账号隔离、脱敏、防提示词注入等隐私机制

## 适用场景

- 让 Claude、Codex 或 Cursor 从聊天记录里找原话、整理群聊、列出待办
- 用演示数据先体验 MCP 接入，无需提供真实记录
- 跨会话检索历史消息并导出为 Obsidian/HTML/CSV/JSONL
- 多账号分别配置独立的同步与 MCP 服务实例

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L11: **让 Claude、Codex 或 Cursor 从你的聊天记录里找原话、整理群聊、列出待办。** ChatVault 在你的电脑上为桌面聊天客户端 4.x 的记录建立索引。搜索在本机完成，没有遥测。你接入的 AI 能看到查询结
> L134: |**MCP**|默认 50 个工具，`--core-only` 为 40 个。可按需选择工具集，另有 5 个固定资源、3 个资源模板和 4 个提示词。支持 stdio、HTTP 和 SSE|
> L255: ChatVault 先使用本机密钥读取客户端的本地 SQLCipher 4 数据库，同步成本机的可读副本，再在副本上搜索和建立索引，最后通过 MCP、REST 或命令行提供给你。读取使用内置的纯 Python SQLCipher

## 星数曲线

```mermaid
xychart-beta
    title "Popcornnnnnnnn/chatvault-mcp 星数(近 5 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 41 --> 606
    line [88, 102, 175, 535, 559]
```

2026-12-26 88 → 2026-12-31 559（+471）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0ec52c530098` · [字段定义](../../DATASET.md)*
