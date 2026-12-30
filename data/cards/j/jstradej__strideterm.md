# jstradej/strideterm

⭐ 23 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/jstradej/strideterm) · 个人维护

**把终端、AI 编码代理、PR 审查、Docker、Git 组织进工作区的终端管理器**

桌面终端工作区管理器，将 shell 标签页、AI 编码代理、代码审查、Docker 管理与 Git 操作按工作区/配置档案组织，支持最多四窗格的 workspace grid、标签分屏与多窗口。代理相关机制包括：Worker/Judge 任务监督、沙箱隔离运行、计划终端 MCP 任务代理、定时自动化，以及区分权限提问与空闲等待的通知系统（可配 auto-approve 并记录审计）。提供文件管理器、内嵌浏览器、SSH/tmux 会话接入，并支持经 LAN 或 Cloudflare 隧道从手机等设备远程访问工作区。托管移动服务需订阅。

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

- 预设标签模板：Shell、Claude Code、Codex、Gemini CLI、GitHub Copilot、OpenCode 等
- Worker/Judge 代理任务监督与沙箱隔离（限制网络与主目录访问）
- GitHub/GitLab/Gitea/Azure DevOps PR 浏览与 AI 代理辅助审查
- LAN/Cloudflare 隧道远程访问，移动端自适应 UI 与触屏文本选择

## 适用场景

- 在多个工作区中并行管理微服务多仓库项目
- 从手机通过远程访问继续桌面上的开发会话
- 用代理定时自动化跑任务并接收通知提醒
- 一站式查看 PR、容器、Git 状态与代理运行结果

## 场景标签

`编码 Agent` `代码审查` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **strIDEterm** organizes your shells, AI coding agents, code reviews, Docker, and Git into workspaces you can access
> L9: - **Workspaces** - organize projects into separate workspaces, each with its own terminal tabs, working directory, a
> L28: - **Agent Task Runner** - supervise coding tasks with Worker and Judge agents from supported AI coding tools — see 

## 星数曲线

```mermaid
xychart-beta
    title "jstradej/strideterm 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-18", "2026-12-30"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-12-01 21 → 2026-12-30 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b6ba223e97ee` · [字段定义](../../DATASET.md)*
