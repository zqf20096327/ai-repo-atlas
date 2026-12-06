# theBGuy/GitDesktop

⭐ 258 · TypeScript · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/theBGuy/GitDesktop) · [官网](https://gitdesktop.app) · 个人维护

**面向开发者的键盘优先 Git 桌面客户端，集成 PR/CI/AI 工作流**

基于 Tauri 2 与 React 19 构建的开源 Git 桌面客户端，覆盖暂存、diff、分支、历史等 git 操作，并将 GitHub、GitLab、Bitbucket 的 PR/MR、CI、issue 流程纳入应用内，另提供离线本地 PR 与 GitHub Actions 管理面板。所有 GitHub 访问经由 `gh` CLI 完成且不存储 token，核心 git 操作依赖系统 `git`。AI 功能贯穿提交信息、评审与 CI 调试，可通过单一开关整体隐藏。支持 Windows/macOS/Linux 安装包、Homebrew 与源码构建。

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

- 应用内完成 PR 评审、评论、批准与合并，支持离线本地 PR
- 统一收件箱聚合 GitHub/GitLab/Bitbucket 的 PR、评审请求与 issue
- 支持将任务交给 Claude Code、Codex、Copilot、opencode 在隔离 worktree/容器中执行
- 双向 MCP：接入自有服务器，或将仓库只读暴露给 Claude Desktop/Cursor/Claude Code

## 适用场景

- 在一个桌面应用中管理三个代码托管平台的 PR 与 CI
- 在隔离 worktree 中运行编码 agent 并审阅其每次改动
- 需要离线创建本地 PR 对比两个分支的场景

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: AI runs through commits, reviews, and CI debugging, with the provider you
> L21: choose (local models included). It's also optional: one switch hides every AI
> L22: surface, leaving a keyboard-first Git client.

## 星数曲线

```mermaid
xychart-beta
    title "theBGuy/GitDesktop 星数(近 11 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 236 --> 260
    line [238, 247, 248, 249, 251, 252, 253, 254, 256, 257, 258]
```

2026-11-06 238 → 2026-12-06 258（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `48fb14eea518` · [字段定义](../../DATASET.md)*
