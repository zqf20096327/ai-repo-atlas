# theBGuy/GitDesktop

⭐ 263 · TypeScript · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/theBGuy/GitDesktop) · [官网](https://gitdesktop.app) · 个人维护

**键盘优先的 AI Git 桌面客户端，管理 GitHub/GitLab/Bitbucket 工作流**

基于 Tauri 2 与 React 19 构建的开源 Git 桌面客户端，覆盖暂存、diff、分支、历史等基础 git 操作，以及 GitHub、GitLab、Bitbucket 上的 PR/MR 全生命周期（评审、评论、合并）、issue、GitHub Actions 运行管理与通知聚合。AI 部分包括提交信息/PR 描述生成、AI 评审与 CI 调试、可接 Claude Code/Codex/Copilot/opencode 的 coding agent 会话、双向 MCP 支持；AI 功能可选，一个开关可隐藏全部 AI 界面。GitHub 访问经由 gh CLI，不存储 token。Windows/macOS/Linux 提供安装包，支持 Homebrew 与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- GitHub/GitLab/Bitbucket 三平台 PR/MR、CI、issue 的统一应用内管理
- AI 提交信息/PR 描述生成与迭代式 AI 代码评审，多 provider 可选含本地模型
- 可托管 Claude Code/Codex/Copilot/opencode 的 agent 会话，在隔离 worktree/容器中运行
- 双向 MCP：自带 MCP server 或将仓库只读暴露给 Claude Desktop/Cursor/Claude Code

## 适用场景

- 在桌面应用内完成跨多个 Git 托管平台的 PR 评审与合并
- 用 AI 生成提交信息、PR 描述并做代码评审与 CI 失败调试
- 通过统一收件箱跟踪跨仓库、跨平台的 PR、评审请求与 issue
- 关闭 AI 开关后作为纯键盘操作的 Git 客户端使用

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: GitDesktop is a free, open-source (Apache-2.0) Git client for Windows, macOS,
> L20: AI runs through commits, reviews, and CI debugging, with the provider you
> L22: surface, leaving a keyboard-first Git client.

## 星数曲线

```mermaid
xychart-beta
    title "theBGuy/GitDesktop 星数(近 13 点)"
    x-axis ["2026-11-13", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 247 --> 264
    line [248, 249, 251, 252, 253, 254, 256, 257, 258, 259, 261, 262, 263]
```

2026-11-13 248 → 2026-12-12 263（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `d1a73e91a08d` · [字段定义](../../DATASET.md)*
