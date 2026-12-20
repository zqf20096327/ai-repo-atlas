# qelphybox/tg-mcp

⭐ 4 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/qelphybox/tg-mcp) · [官网](https://tgmcp.dev) · 个人维护

**把个人 Telegram 账号接入 AI 客户端的远程 MCP 服务器**

非官方的远程 MCP 服务器，通过 MTproto 协议让 Claude、ChatGPT、Gemini、Cursor 等 AI 客户端读取个人 Telegram 账号，并在用户授权范围内写入草稿、发送消息、添加回应与标记已读。接入只需添加一个 URL 并扫描二维码登录，会话由仅客户端持有的密钥加密；写入功能按范围勾选授权，默认只读。提供公共实例与自托管选项，用 Rust 编写，另有实验性的文档读取模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 10+ 个 MCP 工具：读取聊天/消息/成员/媒体、搜索、写草稿、发消息、回应、标记已读
- 扫码登录，会话由 AI 客户端持有的密钥加密
- 写入功能按范围（草稿/发送白名单）授权，默认只读
- 自托管可用自有语音转文字服务替代 Telegram 转写

## 适用场景

- 让 Claude Code 或 ChatGPT 查询我的 Telegram 未读消息
- 让 AI 客户端搜索聊天记录并阅读上下文
- 通过 AI 起草 Telegram 消息，由我手动发送

## 场景标签

 · 领域:AI 客户端连接器/消息平台

## 证据(README 行号)

> L3: **Unofficial** remote MCP server that gives AI clients (Claude, ChatGPT, Gemini, Claude Code, Cursor, …) **read** ac
> L23: **Claude (web/desktop/mobile, free plan too):** Settings → Connectors → Add custom connector → the same URL. **Chat

## 星数曲线

```mermaid
xychart-beta
    title "qelphybox/tg-mcp 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-18", "2026-12-20"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-09 3 → 2026-12-20 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `2592cc775ed9` · [字段定义](../../DATASET.md)*
