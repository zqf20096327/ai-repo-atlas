# gtapps/hermitd

⭐ 92 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/gtapps/hermitd) · [官网](https://hermitd.dev) · 组织维护

**本地自托管的常驻 Claude Code 插件式 Agent**

以 Claude Code 插件形式运行的常驻 Agent：在本机或 Docker 中以用户自己的 Claude 订阅或 API key 运行，可接入 Discord、Telegram、iMessage 等聊天通道，支持多用户与审批策略。通过修改 prompt、容器、skills、routines、hooks、MCP 服务器与 mods 进行定制，提供心跳与例行任务、自带浏览器流程、会话持续化与看门狗恢复、用量面板与用量上限，并可评估与导入其他 Agent 的插件配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 Claude Code 插件运行，无独立 wrapper，可延续原会话
- 心跳/例行任务/watches 支持主动式工作，Monitor 使部分检查不消耗模型 token
- 自带 agent-browser，可保存重复查询为流程并监听页面变化
- 多用户聊天通道接入，含权限、审批与用量上限控制

## 适用场景

- 在团队聊天频道中给常驻 Agent 分派任务并接收结果
- 对本地代码库定时执行例行检查与监控
- 把其他 Agent（OpenClaw/Hermes）的配置迁移到 Claude Code 插件
- 自托管一个可定制的多用户 AI 助手

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L10: # Always-on Claude Code agent, local, fully customizable.
> L14: Make it yours: change its prompt and container, add skills, routines, hooks, MCP servers and mods, and build your o
> L133: Add skills, plugins, hooks, MCP servers, routines, chat commands and mods. The extension contract lists every exte

## 星数曲线

```mermaid
xychart-beta
    title "gtapps/hermitd 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-21", "2026-12-22", "2026-12-27"]
    y-axis "stars" 85 --> 93
    line [86, 87, 88, 89, 91, 92]
```

2026-11-28 86 → 2026-12-27 92（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9697ea76144b` · [字段定义](../../DATASET.md)*
