# JonathanRReed/Apple-MCPs

⭐ 45 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/JonathanRReed/Apple-MCPs) · [官网](https://jonathanrreed.com/projects/apple-mcps/) · 个人维护

**给 AI 客户端提供 macOS 应用本地访问的 MCP 服务器**

一组 Model Context Protocol 服务器，让 MCP 客户端在 macOS 上操作 Mail、Calendar、Reminders、Messages、Contacts、Notes、Shortcuts、Files、System 与 Maps 十个域；提供统一服务器 Apple-Tools-MCP 与按域拆分的独立服务器。安装依赖 Python 3.11+、uv/uvx，支持 stdio 与本机回环 HTTP 传输；按域设置安全模式，含健康检查工具、权限指引与撤销审计记录。README 提示数据并非必然留在本地。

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

- 统一服务器覆盖 10 个 macOS 应用/工具域，可拆为独立服务器
- 按域安全模式（safe_readonly/safe_manage/full_access）与 allowed roots 限制
- 各域提供 health 工具、权限指引工具与 undo 审计记录
- 支持 stdio 默认传输与本机回环 HTTP，附官方一致性测试流程

## 适用场景

- 让 Claude Code/Claude Desktop 等客户端代为创建提醒、查日历、搜邮件
- 通过统一服务器跨应用生成每日/每周简报与通信分拣
- 仅向客户端暴露部分应用时使用独立服务器
- 在安全模式限制下管理代理可读写的目录与发送权限

## 场景标签

 · 领域:AI 生态/MCP 工具集成

## 证据(README 行号)

> L7: MCP servers that let an AI client use Apple apps and macOS tools. Create reminders, send messages, check calendars, 
> L11: Requires Python 3.11+ and macOS. Uses MCP specification `2026-07-28` and Python SDK 2.x, with support for older cli
> L71: MCP `tools/list` returns each tool's schemas and read or write annotations. Use `search_tools` to search names, des

## 星数曲线

```mermaid
xychart-beta
    title "JonathanRReed/Apple-MCPs 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-11-25", "2026-11-27", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-18"]
    y-axis "stars" 33 --> 46
    line [34, 35, 36, 37, 39, 40, 41, 43, 44, 45, 45]
```

2026-11-19 34 → 2026-12-18 45（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `916c8e0a3be0` · [字段定义](../../DATASET.md)*
