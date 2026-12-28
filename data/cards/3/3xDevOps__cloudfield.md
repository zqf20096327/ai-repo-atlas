# 3xDevOps/cloudfield

⭐ 19 · Go · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/3xDevOps/cloudfield) · [官网](https://cloudfield.ai) · 组织维护

**自托管云端运行时：团队共享运行与管理编码 agent**

Cloudfield 是一个可自托管的开发环境与控制器，用于在自有 Linux 服务器上以容器化/虚拟机方式运行长期运行的 AI 编码 agent。每个会话在独立虚拟机与 git 分支中运行，团队成员可在同一会话中观察与操控 agent，会话在合上笔记本后继续运行。用户自带 agent CLI 与各家服务商登录（Claude Code、Codex、OpenCode 等）。要求 x64 机器、嵌套虚拟化、Linux 6.8+、XFS 磁盘与 Docker Engine。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个会话运行在独立虚拟机与 git 分支中，可拉取分支审查或让 agent 开 PR
- 多人共享一台服务器，按工作区与权限控制会话观察与操控
- 提供桌面客户端与 CLI（macOS/Windows/Linux）及 Android APK 仪表盘
- agent 在服务器上持续运行，合上笔记本不中断

## 适用场景

- 团队共享一台服务器集中运行各成员的编码 agent
- 合上笔记本后让长时任务在自有硬件上继续执行
- 远程从手机或桌面端查看和操控 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **A self-hostable development environment and controller for AI coding agents running in the cloud, for teams of eng
> L12: Cloudfield is a self-hostable development environment for long-running AI coding agents. Your team can work togethe
> L80: - You bring your own agent CLIs and logins: Claude Code, Codex, OpenCode and

## 星数曲线

```mermaid
xychart-beta
    title "3xDevOps/cloudfield 星数(近 8 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-16", "2026-12-22", "2026-12-28"]
    y-axis "stars" 11 --> 20
    line [12, 13, 14, 15, 16, 17, 19, 19]
```

2026-11-29 12 → 2026-12-28 19（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `cda8ed55d69c` · [字段定义](../../DATASET.md)*
