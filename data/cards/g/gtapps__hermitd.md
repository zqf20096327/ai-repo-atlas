# gtapps/hermitd

⭐ 94 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/gtapps/hermitd) · [官网](https://hermitd.dev) · 组织维护

**自托管、可定制的持久化 Claude Code 常驻 agent 插件**

以 Claude Code 插件形式运行的常驻 agent：每个 agent 独立文件夹与 Git 仓库，支持持续工作状态、会话交接、外部 watchdog 会话恢复、心跳与定时例程、聊天渠道分派任务。可自定义 prompt、容器、skills、hooks、MCP servers 与 mods，提供角色与权限控制、用量上限、dashboard 与 evals。依赖既有 Claude 订阅或 API key，支持插件安装、bootstrap 脚本与 Docker Compose 部署三种安装路径。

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

- 作为 Claude Code 插件运行，沿用原生 plugins、Artifacts 与 evals
- 支持 Discord、Telegram、iMessage 等渠道接入与多用户权限控制
- 心跳检查与例程 precheck 在模型外运行，节省 token
- raw/ 到 compiled/ 的知识维护与 /recall 会话检索

## 适用场景

- 让 agent 在自己机器上 7x24 常驻执行定时与主动任务
- 团队通过现有聊天渠道共同分派工作并管理权限
- 从 OpenClaw/Hermes 等其他 agent 迁移并复用其插件

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L4:  Claude Code Plugin
> L10: # Persistent Claude Code agent, local, fully customizable.
> L14: **Make it yours.** Change its prompt and container, add skills, routines, hooks, MCP servers and mods, and build yo

## 星数曲线

```mermaid
xychart-beta
    title "gtapps/hermitd 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-21", "2026-12-22", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 87 --> 95
    line [88, 89, 91, 92, 93, 94, 94]
```

2026-12-02 88 → 2026-12-31 94（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `9262556d8595` · [字段定义](../../DATASET.md)*
