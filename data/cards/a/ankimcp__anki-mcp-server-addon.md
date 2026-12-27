# ankimcp/anki-mcp-server-addon

⭐ 120 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/ankimcp/anki-mcp-server-addon) · [官网](https://ankimcp.ai) · 组织维护

**在 Anki 内运行 MCP 服务器的插件，让 AI 助手读写卡片库**

以 Anki 插件形式在本地运行一个 MCP 服务器（默认 127.0.0.1:3141），将用户的 Anki 卡片集合通过 Model Context Protocol 暴露给 Claude Desktop、Claude Code、Opencode 等 MCP 客户端，支持 AI 参与学习复习、卡片创建与集合管理。提供内置隧道实现远程访问（需 ankimcp.ai 账号）、DNS-rebinding 防护、可选 API key、工具级启用/禁用与诊断日志。安装途径为 AnkiWeb 代码、GitHub Releases 或 Nix flake。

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

- 在 Anki 内运行本地 MCP HTTP 服务器，兼容任意 MCP 客户端
- 内置远程隧道（WebSocket 中继）与 Cloudflare Tunnel/ngrok 兼容
- 每个工具声明 readOnlyHint/destructiveHint 等 MCP 注解，支持禁用工具以省 token
- DNS-rebinding 防护与可选 Bearer API key

## 适用场景

- 让 Claude 直接在我的 Anki 卡片库里建卡和改字段
- 远程访问家中电脑上的 Anki 集合给 AI 客户端用
- 用 AI 客户端批量读取卡片调度统计做分析

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L7: An Anki addon that exposes your collection to AI assistants via the Model Context Protocol (MCP).
> L13: AnkiMCP Server runs a local MCP server inside Anki, allowing AI assistants like Claude to interact with your flashc
> L27: - **MCP protocol** - Compatible with any MCP client (Claude Desktop, etc.)

## 星数曲线

```mermaid
xychart-beta
    title "ankimcp/anki-mcp-server-addon 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-27"]
    y-axis "stars" 109 --> 120
    line [110, 112, 114, 115, 116, 118, 119, 119]
```

2026-11-28 110 → 2026-12-27 119（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `de4690157c42` · [字段定义](../../DATASET.md)*
