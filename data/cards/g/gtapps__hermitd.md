# gtapps/hermitd

⭐ 91 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/gtapps/hermitd) · [官网](https://hermitd.dev) · 组织维护

**自托管的常驻 Claude Code 代理插件，可深度定制**

以 Claude Code 插件形式运行的常驻代理：复用用户已有的 Claude 订阅或 API key，在本地机器或 Docker 容器中运行，无独立包装层。核心机制包括心跳与例程（routine）驱动的主动任务、watch 监听变化、聊天渠道接入（Discord/Telegram/iMessage 等）、自带 agent-browser 浏览器与保存的流程回放、会话连续性与看门狗恢复、以及 skills/hooks/MCP/mods 等扩展点。需 Claude Code 2.1.354+ 与 Bun 1.5.0+，本机启动需 tmux。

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

- 以插件形式直接运行在 Claude Code 内，复用订阅计费而非按 token API 计费
- 心跳、例程、watch 实现主动与定时任务，Monitor 预检不消耗模型 token
- 支持多用户聊天渠道接入与按渠道的权限、审批策略
- 提供 skills/hooks/MCP/routines/mods 扩展点与本地 evals

## 适用场景

- 在团队聊天渠道中给代理分配任务并接收结果
- 让代理定时巡检项目、盯 CI 与 PR 并回报变化
- 在本地机器或容器中搭建长期运行的自动化代理
- 从其他代理（OpenClaw 等）迁移配置复用插件

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L4:  Claude Code Plugin
> L10: # Always-on Claude Code agent, local, fully customizable.
> L14: Make it yours: change its prompt and container, add skills, routines, hooks, MCP servers and mods, and build your o

## 星数曲线

```mermaid
xychart-beta
    title "gtapps/hermitd 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-21", "2026-12-22", "2026-12-26"]
    y-axis "stars" 84 --> 92
    line [85, 86, 87, 88, 89, 91, 91]
```

2026-11-27 85 → 2026-12-26 91（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `41639dee7091` · [字段定义](../../DATASET.md)*
