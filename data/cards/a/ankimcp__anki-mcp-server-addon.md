# ankimcp/anki-mcp-server-addon

⭐ 119 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/ankimcp/anki-mcp-server-addon) · [官网](https://ankimcp.ai) · 组织维护

**让 AI 助手通过 MCP 操作 Anki 卡片库的 Anki 插件**

在 Anki 内运行本地 MCP 服务器（默认 127.0.0.1:3141），通过 Model Context Protocol 将牌组暴露给 AI 助手，支持 AI 参与学习复习、建卡与牌组管理。提供内置远程隧道（WebSocket 中继，需 ankimcp.ai 账号、OAuth 设备流登录）实现公网访问；含 Host/Origin 白名单防 DNS 重绑定、可选 Bearer API key、工具级禁用与读写注解、日志脱敏等机制。通过 AnkiWeb 代码、GitHub Releases 或 Nix 安装，支持 macOS/Windows/Linux（x64/ARM）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 HTTP MCP 服务器随 Anki 自动启动，兼容任意 MCP 客户端
- 内置隧道提供公网 HTTPS URL，支持 Cloudflare Tunnel/ngrok 等替代
- MCP 工具注解（readOnlyHint/destructiveHint 等）与工具级禁用配置
- GUI 复习工具与牌组描述/字段管理、批量卡片统计等工具集

## 适用场景

- 让 Claude Desktop 直接操作我的 Anki 牌组建卡与管理
- 出门在外通过隧道地址让 AI 助手访问家里 Anki 的卡片
- 用 AI 客户端批量读取卡片调度数据做学习分析

## 场景标签

 · 领域:学习工具/AI 集成

## 证据(README 行号)

> L7: An Anki addon that exposes your collection to AI assistants via the Model Context Protocol (MCP).
> L11: AnkiMCP Server runs a local MCP server inside Anki, allowing AI assistants like Claude to interact with your flashc
> L25: - **MCP protocol** - Compatible with any MCP client (Claude Desktop, etc.)

## 星数曲线

```mermaid
xychart-beta
    title "ankimcp/anki-mcp-server-addon 星数(近 11 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-29", "2026-11-30", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-19"]
    y-axis "stars" 104 --> 120
    line [105, 106, 109, 110, 112, 114, 115, 116, 118, 119, 119]
```

2026-11-20 105 → 2026-12-19 119（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `d3bffd95f550` · [字段定义](../../DATASET.md)*
