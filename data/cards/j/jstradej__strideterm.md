# jstradej/strideterm

⭐ 23 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/jstradej/strideterm) · 个人维护

**把终端、AI 编码代理、PR 审查与 Docker 组织进可远程访问的工作区**

面向开发者的工作区式开发终端：将 shell 标签页、AI 编码代理、PR 审查、Docker 管理与 Git 集成组织为按项目划分的 workspace，支持多仓库工作区、分屏网格、SSH/tmux 会话接入，以及经 LAN 或 Cloudflare 隧道从手机等设备远程访问。关键机制包括：以标签模板接入 Claude Code、Codex、Gemini CLI 等代理，Worker/Judge 任务监督，沙箱隔离运行代理，SQLite 审计的自动批准，以及基于 OSC 133 与静默启发式的代理完成/提问通知。免费本地功能与需订阅的托管移动服务区分发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 标签模板接入 Shell、Claude Code、Codex、Gemini CLI、GitHub Copilot、OpenCode 等预设
- 代理沙箱隔离运行，自动批准带 SQLite 审计记录
- GitHub/GitLab/Gitea/Azure DevOps PR 审查与 Jira 集成
- LAN/Cloudflare 远程访问，移动端自适应 Web UI 与触屏文本选择

## 适用场景

- 在同一界面按项目管理多个仓库的终端与代理任务
- 在手机上通过远程访问查看和操作开发工作区
- 定时或事件触发运行代理，收到任务完成与权限提问通知

## 场景标签

 · 领域:开发者工具/终端工作区管理

## 证据(README 行号)

> L3: **strIDEterm** organizes your shells, AI coding agents, code reviews, Docker, and Git into workspaces you can access
> L10: - **Tab Templates** - quickly add Shell, Claude Code, Codex, Gemini CLI, GitHub Copilot, OpenCode, Dev Server, File
> L25: - **Agent Task Runner** - supervise coding tasks with Worker and Judge agents from supported AI coding tools — see 

## 星数曲线

```mermaid
xychart-beta
    title "jstradej/strideterm 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-18", "2026-12-24"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-11-25 21 → 2026-12-24 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `43217e28a429` · [字段定义](../../DATASET.md)*
