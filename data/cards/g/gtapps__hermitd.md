# gtapps/hermitd

⭐ 91 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/gtapps/hermitd) · [官网](https://hermitd.dev) · 组织维护

**自托管的常驻 Claude Code 代理插件，可定制**

以 Claude Code 插件形式运行的常驻代理：复用用户的 Claude 订阅或 API key，在本机或 Docker 中执行任务。核心机制包括心跳与定时例程（precheck 可在模型外运行以省 token）、会话连续性与看门狗恢复、自管理浏览器（agent-browser）与可复放的保存流程、经 Discord/Telegram/iMessage 等聊天渠道指派与审批工作、skills/hooks/MCP/routines 等扩展点，以及内建 evals 与 dashboard。要求 Claude Code 2.1.337+、Bun 1.5.0+，Linux/macOS 或 Windows WSL2，本机运行需 tmux，Docker 需 Compose v2.17+。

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

- 作为 Claude Code 原生插件运行，无独立包装层，可在终端/Claude 应用续接同一会话
- 心跳、定时例程与 watches 支持主动执行，precheck 与 Monitor 在模型外运行以节省 token
- agent-browser 支持保存流程复放请求、页面变化监听，手机可远程接管
- 多用户多渠道接入，带每渠道权限、审批策略与凭证代理

## 适用场景

- 在团队聊天渠道里给常驻代理指派开发任务并接收结果
- 定时监控页面、CI 状态或日志变化并按需提醒
- 将现有 OpenClaw/Hermes 代理的技能与配置迁移过来
- 让代理在本地访问数据库、SSH 与局域网设备执行操作

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L2:  Claude Code Plugin
> L12: Make it yours: change its prompt and container, add skills, routines, hooks, MCP servers and mods, and build your o
> L14: **Multi-user, channel-agnostic.** Connect **Discord, Telegram, iMessage, any compatible Claude Code channel**, or a

## 星数曲线

```mermaid
xychart-beta
    title "gtapps/hermitd 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-21", "2026-12-22"]
    y-axis "stars" 84 --> 92
    line [85, 86, 87, 88, 89, 91]
```

2026-11-23 85 → 2026-12-22 91（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `103938aab3a2` · [字段定义](../../DATASET.md)*
