# theBGuy/GitDesktop

⭐ 271 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/theBGuy/GitDesktop) · [官网](https://gitdesktop.app) · 个人维护

**键盘优先的 Git 桌面客户端，覆盖 PR 循环与可选 AI**

基于 Tauri + React 的开源 Git 桌面客户端，支持 Windows/macOS/Linux。核心功能是暂存、diff、分支与历史管理，并在应用内完成 GitHub、GitLab、Bitbucket 的完整 PR 流程（评审、检查、合并），集成 Issues、Discussions、Jira、GitHub Actions 面板与本地离线 PR。AI 部分提供提交信息与 PR 描述起草、迭代式代码评审、CI 失败日志归因，以及托管 Claude Code 等编码 agent 在独立 worktree 中工作；可在设置中隐藏全部 AI 功能。签名校验后台更新，token 不落地、经 gh/glab 代理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 在应用内完成 GitHub/GitLab/Bitbucket 的评审-检查-合并完整 PR 循环
- AI 起草提交信息与 PR 描述，迭代式评审与 CI 失败归因
- 托管 Claude Code/Codex/Copilot 等 agent 在独立 worktree 或容器中运行
- 双向 MCP：向 agent 注入服务器或将仓库只读暴露给外部工具

## 适用场景

- 不切浏览器完成多平台托管仓库的 PR 评审与合并
- 让 AI 起草提交信息和 PR 描述并调试失败的 CI 任务
- 在应用内统一管理 GitHub/GitLab 的 PR、issue 和通知收件箱
- 为编码 agent 提供带隔离 worktree 的受监督执行环境

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: GitDesktop is a free, open-source Git client for Windows, macOS and Linux.
> L21: hides all of it.
> L128: - **Hide AI features** (Settings → General) hides every AI surface, mutes AI

## 星数曲线

```mermaid
xychart-beta
    title "theBGuy/GitDesktop 星数(近 17 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 251 --> 272
    line [252, 253, 254, 256, 257, 258, 259, 261, 262, 263, 265, 266, 267, 271, 270, 271, 271]
```

2026-11-24 252 → 2026-12-23 271（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `6030adba0516` · [字段定义](../../DATASET.md)*
