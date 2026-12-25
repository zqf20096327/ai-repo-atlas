# jstradej/strideterm

⭐ 23 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/jstradej/strideterm) · 个人维护

**把终端、AI 编码代理、Git/Docker 组织进可远程访问的工作区**

一款工作区式终端/开发环境管理器：按项目组织终端标签页、工作目录与配置，内置 Shell、多种 AI 编码代理、文件管理器、浏览器等预设标签模板。围绕代理提供任务运行器（Worker/Judge）、计划任务自动化、权限提示通知与可选自动审批（含 SQLite 审计）、沙箱隔离运行。集成 GitHub/GitLab/Gitea/Azure DevOps 的 PR 审查与 Jira 工单流。通过 LAN 或 Cloudflare 隧道从手机等设备远程访问；本地功能免费，托管移动端服务需订阅。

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

- 工作区+标签模板组织 Shell、Claude Code/Codex/Gemini CLI 等代理标签
- Agent Task Runner、定时自动化与代理权限提示通知/审计（SQLite 记录）
- GitHub/GitLab/Gitea/Azure DevOps PR 审查与 Jira 集成
- LAN/Cloudflare 隧道远程访问，移动端自适应 UI 与触控选文本

## 适用场景

- 在手机上通过远程访问查看和操作开发工作区
- 用一个界面同时管理微服务多仓库的 Git 操作
- 让多个 AI 编码代理在沙箱中跑任务并集中处理审批请求

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **strIDEterm** organizes your shells, AI coding agents, code reviews, Docker, and Git into workspaces you can access
> L10: - **Tab Templates** - quickly add Shell, Claude Code, Codex, Gemini CLI, GitHub Copilot, OpenCode, Dev Server, File
> L24: - **Working in isolation** - run a workspace's AI agents in a sandbox that cannot read your home folder or reach th

## 星数曲线

```mermaid
xychart-beta
    title "jstradej/strideterm 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-18", "2026-12-25"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-11-26 21 → 2026-12-25 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `886bfe66fea5` · [字段定义](../../DATASET.md)*
