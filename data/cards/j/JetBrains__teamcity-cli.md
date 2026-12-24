# JetBrains/teamcity-cli

⭐ 135 · Go · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/JetBrains/teamcity-cli) · [官网](https://jb.gg/tc/docs) · 组织维护

**TeamCity 官方命令行客户端，支持 AI 编码代理调用**

JetBrains 官方的 TeamCity CLI（Go 编写），通过 REST API 覆盖 CI/CD 日常操作：触发与查看构建、跟踪日志、管理队列、作业与项目设置、打开构建代理终端并远程执行命令。每次登录后凭据持久化，支持多服务器切换，所有命令提供 --json/--plain 输出供脚本集成，并内置 --web 跳转对应 UI 页面。面向使用 TeamCity 的开发者与 CI/CD 运维者。附带 Agent Skill 安装机制，可将使用指南注入 Claude Code、Cursor 等编码代理，使其代为驱动该 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 auth/run/job/project/pipeline/queue/agent/pool 等命令组，含 agent term/exec 远程终端
- TEAMCITY_RO=1 只读模式、HTTPS 不降级、跨域下载不带凭据等安全设计
- teamcity skill install 将 Agent Skill 注入 Claude Code/Cursor 等编码代理
- 全命令支持 --json/--plain 输出与 --web UI 跳转，可直接调用 REST API

## 适用场景

- 在终端里触发构建、跟踪日志、管理构建队列与代理
- 在 CI/CD 脚本中以 JSON 输出集成 TeamCity 操作
- 让 Claude Code/Cursor 等编码代理通过技能代为操作 TeamCity
- 在 GitHub Actions 向 TeamCity 迁移时由代理协助完成流水线创建

## 场景标签

 · 领域:开发工具/CI-CD

## 证据(README 行号)

> L5: `teamcity` is the official command-line client for TeamCity. Use it to start builds, tail logs, and check the queue,
> L132: ## For AI agents
> L134: The CLI ships with an Agent Skill that teaches coding agents (Claude Code, Cursor, and others) how to drive `teamc

## 星数曲线

```mermaid
xychart-beta
    title "JetBrains/teamcity-cli 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-04", "2026-12-23", "2026-12-24"]
    y-axis "stars" 130 --> 136
    line [131, 132, 133, 134, 135, 135]
```

2026-11-25 131 → 2026-12-24 135（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1de11ffb7895` · [字段定义](../../DATASET.md)*
