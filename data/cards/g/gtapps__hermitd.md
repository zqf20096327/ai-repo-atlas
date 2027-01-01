# gtapps/hermitd

⭐ 94 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/gtapps/hermitd) · [官网](https://hermitd.dev) · 组织维护

**自托管持久化 Claude Code 代理插件，可定制可多用户**

以 Claude Code 插件形式运行的持久化代理，部署在用户自己的机器上并使用其 Claude 订阅或 API key。提供会话延续与状态存档、心跳与定时例程、经 Discord/Telegram/iMessage 等 chat 渠道派发任务、自带 agent-browser 浏览器、角色与权限组、usage 仪表盘，以及 skills/hooks/MCP/mods 扩展点与 evals。支持插件安装、bootstrap 脚本或 Docker Compose 部署，需 tmux 或 Docker。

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

- 持久化状态与外部 watchdog 会话恢复，跨 compaction/restart 延续
- 多用户多渠道：Discord/Telegram/iMessage/OpenClaw 经 hermitd-relay 接入
- 自建角色与权限组，基于 Claude Code 原生 hooks/permissions
- 扩展点覆盖 skills、hooks、MCP、routines、mods，并复用其他 agent 的插件

## 适用场景

- 为个人或团队运行一个常驻的 Claude Code 代理处理例行工作
- 在聊天渠道里给代理派任务并跟踪进度与待决策项
- 基于扩展点定制属于自己团队风格的 agent 并跑 evals

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: # Persistent Claude Code agent, local, fully customizable.
> L14: **Make it yours.** Change its prompt and container, add skills, routines, hooks, MCP servers and mods, and build yo

## 星数曲线

```mermaid
xychart-beta
    title "gtapps/hermitd 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-21", "2026-12-22", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 87 --> 95
    line [88, 89, 91, 92, 93, 94, 94]
```

2026-12-03 88 → 2027-01-01 94（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `493988548a5f` · [字段定义](../../DATASET.md)*
