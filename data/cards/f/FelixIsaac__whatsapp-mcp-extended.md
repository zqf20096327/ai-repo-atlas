# FelixIsaac/whatsapp-mcp-extended

⭐ 57 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/FelixIsaac/whatsapp-mcp-extended) · 个人维护

**给 AI agent 提供 WhatsApp 消息能力的 MCP 服务器（26 个工具）**

基于 AdamRussak/whatsapp-mcp（其 fork 自 lharries/whatsapp-mcp）扩展的 WhatsApp MCP 服务器，通过 Go + whatsmeow 桥接与 Python MCP 服务器通信。提供消息收发、搜索、媒体、群组管理、反应、投票、消息编辑、webhook、在线状态等 26 个默认工具，支持按 toolset 裁剪 agent 上下文。Docker 一键部署，可通过 claude_desktop_config.json 接入 Claude Desktop / Cursor。README 提示这是使用非官方 API 的第三方桥接，需使用专用号码并承担封号风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 26 个默认 MCP 工具，支持 10 种 toolset 按需裁剪
- 实时 webhook：HMAC-SHA256 签名、正则匹配、指数退避重试
- Docker 部署 + 8 位配对码免扫码配对
- raw 数据优先的响应设计，减少消费 LLM 的 token 浪费

## 适用场景

- 让 Claude Desktop / Cursor 通过 MCP 读写和管理 WhatsApp 消息
- 用 webhook 触发自动化流程处理来报
- 批量管理群组、联系人、频道与媒体文件

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: An extended Model Context Protocol (MCP) server for WhatsApp with a toolset-gated, agent-facing surface for messagin
> L44: ### Claude Desktop / Cursor Integration
> L162: * **Do One Thing Well:** Be a rock-solid, production-grade transport layer to WhatsApp (socket lifecycle, messagin

## 星数曲线

```mermaid
xychart-beta
    title "FelixIsaac/whatsapp-mcp-extended 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 44 --> 58
    line [45, 46, 47, 49, 51, 52, 53, 54, 55, 56, 57, 57]
```

2026-12-04 45 → 2027-01-02 57（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `fa37ac40a568` · [字段定义](../../DATASET.md)*
