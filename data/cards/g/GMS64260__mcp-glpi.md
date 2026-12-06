# GMS64260/mcp-glpi

⭐ 40 · TypeScript · MIT · 推送 2026-11-26 · [GitHub](https://github.com/GMS64260/mcp-glpi) · 个人维护

**让 AI 助手通过 MCP 操作 GLPI ITSM 的服务器**

面向 GLPI（开源 IT 服务管理套件）的 Model Context Protocol 服务器：向 Claude Desktop、Claude Code、Cursor、Open WebUI 等 MCP 客户端提供 48 个工具，覆盖工单、问题、变更、资产、用户、知识库、多条件搜索与报表。输出为适配模型上下文窗口的紧凑 JSON；写操作带注解，可用单一环境变量切换为只读模式；v3 的 50 个工具名保留为隐藏别名。支持 stdio 与 streamable HTTP 两种传输，含重试、会话管理与 Bearer 鉴权选项。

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

- 48 个工具分 9 个工具集，覆盖工单/资产/知识库/搜索/报表
- GLPI_READ_ONLY 一键切换只读模式，写工具带 destructiveHint 注解
- 支持 stdio 与 streamable HTTP 传输，HTTP 模式带 Bearer 鉴权与 DNS-rebinding 防护
- GET 重试、429 处理、401 会话重开等容错机制

## 适用场景

- 让 Claude/Cursor 通过对话查询和创建 IT 工单
- IT 服务台用自然语言做资产与工单报表
- 自建 GLPI 实例接入 MCP 客户端生态

## 场景标签

 · 领域:IT 服务管理/AI 集成

## 证据(README 行号)

> L3: A Model Context Protocol server for
> L5: suite. It gives an AI assistant (Claude Desktop, Claude Code, Cursor, Open
> L6: WebUI, any MCP client) 46 tools over the GLPI REST API: tickets and their

## 星数曲线

```mermaid
xychart-beta
    title "GMS64260/mcp-glpi 星数(近 8 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-11-19", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-06"]
    y-axis "stars" 32 --> 41
    line [33, 34, 35, 36, 37, 38, 40, 40]
```

2026-11-06 33 → 2026-12-06 40（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `af131f2f0beb` · [字段定义](../../DATASET.md)*
