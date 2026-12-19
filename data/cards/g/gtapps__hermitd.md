# gtapps/hermitd

⭐ 88 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/gtapps/hermitd) · [官网](https://hermitd.dev) · 组织维护

**本地自托管的常驻 Claude Code 代理插件，供个人或团队使用**

以 Claude Code 插件形式部署在自有机器上的常驻 agent：复用用户的 Claude 订阅或 API key，无需新包装层。可自定义提示词、容器、skills、hooks、MCP 服务器与 mods，提供心跳/routines/watches 的主动式任务、watchdog 会话恢复、聊天渠道接入（Discord/Telegram/iMessage 等）、专属 agent-browser、任务仪表盘与用量控制。支持 Linux/macOS/WSL2，本机或 Docker 运行，MIT 许可。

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

- 作为 Claude Code 插件直接运行，无新 wrapper 或独立 agent loop
- 心跳、routines、watches 实现主动式与定时任务，Monitor 使部分检查不消耗模型 token
- 多用户多渠道接入，含权限与审批策略、聊天级权限隔离
- 自带 agent-browser，重复查询可保存为可重放的浏览器流程

## 适用场景

- 在自有机器上运行常驻 agent 处理定时与被动任务
- 让团队成员通过聊天渠道向 agent 派活并接收结果
- 通过 skills、hooks、MCP 定制属于自己的 Claude Code agent
- 用 evals 评估自己 agent 的行为表现

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L2:  Claude Code Plugin
> L8: # Always-on Claude Code agent, local, fully customizable.
> L10: Run it on your own machine and your **Claude subscription**, for **you** or **your team**.

## 星数曲线

```mermaid
xychart-beta
    title "gtapps/hermitd 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-19"]
    y-axis "stars" 84 --> 89
    line [85, 86, 87, 88, 88]
```

2026-11-20 85 → 2026-12-19 88（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b0ab5725e1ca` · [字段定义](../../DATASET.md)*
