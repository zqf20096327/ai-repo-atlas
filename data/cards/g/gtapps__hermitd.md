# gtapps/hermitd

⭐ 88 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/gtapps/hermitd) · [官网](https://hermitd.dev) · 组织维护

**自托管的 Claude Code 常驻 Agent 插件，可定制可多用户**

hermitd 是以 Claude Code 插件形式分发的常驻 Agent 运行环境：在用户自己的机器和 Claude 订阅上运行，无独立包装层，可继续使用 Claude Code 的会话、插件、Artifacts 与 evals。提供持续性状态与看门狗恢复、心跳/例程/监视等主动工作机制，接入 Discord、Telegram、iMessage 等聊天渠道，并支持自管浏览器、技能/MCP/hooks 扩展与 Docker 部署。安装支持插件市场、bootstrap 脚本与 Docker Compose。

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

- 作为 Claude Code 插件运行，复用其会话、插件、Artifacts 与 evals
- 心跳、例程、监视实现主动式任务，Monitor 与 prechecks 可在模型外运行
- 多用户聊天渠道接入与聊天级权限、审批策略
- 自管 agent-browser，重复查询可保存为可重放流程

## 适用场景

- 在团队聊天渠道中部署常驻助手分配与跟踪任务
- 把定时例程、页面监视和提醒交给本地 Agent 执行
- 从 OpenClaw/Hermes 等其他 Agent 迁移配置与插件

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L8: # Always-on Claude Code agent, local, fully customizable.
> L12: Make it yours: change its prompt and container, add skills, routines, hooks, MCP servers and mods, and build your o
> L18: **It's Claude Code.** No new harness, no wrapper. Continue the same session in your terminal or the Claude app via 

## 星数曲线

```mermaid
xychart-beta
    title "gtapps/hermitd 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-18"]
    y-axis "stars" 84 --> 89
    line [85, 86, 87, 88, 88]
```

2026-11-19 85 → 2026-12-18 88（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `cfcc3ed35f2f` · [字段定义](../../DATASET.md)*
