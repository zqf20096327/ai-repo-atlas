# gtapps/hermitd

⭐ 91 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/gtapps/hermitd) · [官网](https://hermitd.dev) · 组织维护

**自托管的常驻 Claude Code 插件 agent，可定制**

以 Claude Code 插件形式安装的常驻 agent，运行在用户自己的机器和 Claude 订阅（或 API key）上。通过心跳、例程、watch 与 watchdog 实现主动工作与会话恢复；可接入 Discord、Telegram、iMessage 等聊天渠道并支持多用户与审批策略；自带 agent-browser 浏览器，支持保存可重放的查询流。通过 skills、hooks、MCP servers、routines、mods 等扩展点构建自己的 agent。运行依赖 tmux（本机）或 Docker Compose v2.17+（容器）。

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

- 以 Claude Code 插件安装，复用同一会话、原生插件、Artifacts 与 evals
- 多用户、多渠道接入（Discord/Telegram/iMessage/OpenClaw 中继），按渠道配置权限与审批策略
- 心跳/例程/watch 主动工作，Monitor 与 prechecks 在模型外运行以节省 token
- 自带浏览器（agent-browser），重复查询可保存为一键重放流程

## 适用场景

- 让团队在现有聊天渠道中向常驻 agent 分派任务并接收结果
- 定时例程与页面监控（如跟踪 CI 失败、PR 阻塞状态）
- 用自己仓库的工具与权限构建定制 agent 并跑 Claude Code evals
- 在 Docker 中安全运行无人值守 agent，凭据留在容器外

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4:  Claude Code Plugin
> L10: # Always-on Claude Code agent, local, fully customizable.
> L14: Make it yours: change its prompt and container, add skills, routines, hooks, MCP servers and mods, and build your o

## 星数曲线

```mermaid
xychart-beta
    title "gtapps/hermitd 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 84 --> 92
    line [85, 86, 87, 88, 89, 91, 91]
```

2026-11-24 85 → 2026-12-23 91（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d5366bb0dc02` · [字段定义](../../DATASET.md)*
