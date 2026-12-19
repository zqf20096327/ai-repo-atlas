# JonathanRReed/Apple-MCPs

⭐ 45 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/JonathanRReed/Apple-MCPs) · [官网](https://jonathanrreed.com/projects/apple-mcps/) · 个人维护

**让 AI 客户端通过 MCP 访问 macOS 十款应用的服务器**

为 MCP 客户端提供对 macOS 原生应用的本地访问：覆盖邮件、日历、提醒事项、信息、通讯录、备忘录、快捷指令、文件、系统与地图，提供统一服务器与按应用拆分的独立服务器两种形态。通过 uvx 运行，支持 stdio 与仅绑定回环地址并要求 bearer token 的 Streamable HTTP；内置各应用安全模式、文件夹/日历白名单、权限检查与撤销工具，状态文件支持审计与 undo。要求 Python 3.11+ 与 macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一服务器合并十款应用工具，另提供单应用独立服务器
- HTTP 传输默认强制 bearer token、仅限回环绑定并校验 Host/Origin
- 每应用提供 health/permission_guide/permission_recheck 权限自检工具
- 提供 Python 工具目录与 wrapper 生成物支持 code-mode 调用

## 适用场景

- 让 Claude Code 或 Codex 代理创建提醒、发消息、查日历
- 通过 MCP 工具搜索邮件与管理本地文件
- 在回环 HTTP 上以 token 鉴权方式接入自建 MCP 客户端

## 场景标签

 · 领域:AI 基础设施/MCP 工具接入

## 证据(README 行号)

> L7: MCP servers that let an AI client use Apple apps and macOS tools. Create reminders, send messages, check calendars, 
> L11: Requires Python 3.11+ and macOS. Uses MCP specification `2026-07-28` and Python SDK 2.x, with support for older cli
> L20: claude mcp add --transport stdio --scope user apple-tools -- uvx apple-tools-mcp

## 星数曲线

```mermaid
xychart-beta
    title "JonathanRReed/Apple-MCPs 星数(近 11 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-25", "2026-11-27", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-19"]
    y-axis "stars" 33 --> 46
    line [34, 35, 36, 37, 39, 40, 41, 43, 44, 45, 45]
```

2026-11-20 34 → 2026-12-19 45（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `5a25156a033d` · [字段定义](../../DATASET.md)*
