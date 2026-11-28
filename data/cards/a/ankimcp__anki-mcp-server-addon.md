# ankimcp/anki-mcp-server-addon

⭐ 110 · Python · NOASSERTION · 推送 2026-11-25 · [GitHub](https://github.com/ankimcp/anki-mcp-server-addon) · [官网](https://ankimcp.ai) · 组织维护

**在 Anki 内运行 MCP 服务器的插件：让 AI 助手读写卡组**

一个 Anki 插件，在 Anki 内启动本地 MCP 服务器（默认 127.0.0.1:3141），使 Claude Desktop、Claude Code、Opencode 等 MCP 客户端能够对记忆卡片库执行制卡、字段管理、牌组描述维护、批量统计和 GUI 复习答题等操作。支持 Cloudflare Tunnel、ngrok 或内置隧道实现远程访问，提供 Host/Origin 校验、可选 API key、诊断日志与按工具禁用等配置。安装方式包括 AnkiWeb 代码、GitHub Releases 安装包和 Nix flake。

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

- 在 Anki 内运行本地 HTTP MCP 服务器，兼容任何 MCP 客户端
- 内置 WebSocket 隧道（ankimcp.ai 账号）实现公网远程访问
- 工具级注解（readOnlyHint/destructiveHint 等）与按名称禁用工具的配置
- DNS-rebinding 防护与可选 Bearer API key

## 适用场景

- 让 AI 助手帮我批量制卡和维护牌组
- 出门在外通过隧道让 AI 访问家里的卡片库
- 用 AI 分析整副牌组的复习调度数据

## 场景标签

`AI 助手` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L7: An Anki addon that exposes your collection to AI assistants via the Model Context Protocol (MCP).
> L11: AnkiMCP Server runs a local MCP server inside Anki, allowing AI assistants like Claude to interact with your flashc
> L25: - **MCP protocol** - Compatible with any MCP client (Claude Desktop, etc.)

## 星数曲线

```mermaid
xychart-beta
    title "ankimcp/anki-mcp-server-addon 星数(近 15 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-28", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-28"]
    y-axis "stars" 92 --> 111
    line [93, 94, 95, 96, 97, 93, 100, 101, 102, 103, 105, 106, 109, 110, 110]
```

2026-10-26 93 → 2026-11-28 110（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 low · 依据 README sha `5d4a689a12f2` · [字段定义](../../DATASET.md)*
