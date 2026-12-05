# theBGuy/GitDesktop

⭐ 257 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/theBGuy/GitDesktop) · [官网](https://gitdesktop.app) · 个人维护

**面向开发者的 AI 原生键盘优先 Git 桌面客户端**

基于 Tauri 2 与 React 19 的跨平台 Git 桌面客户端，覆盖 GitHub、GitLab、Bitbucket 三大托管的 PR/MR、CI 与仓库管理，并通过 gh CLI 访问 GitHub。AI 功能贯穿提交信息生成、代码评审、CI 调试与编码代理编排（Claude Code、Codex、Copilot、opencode），支持本地模型与多提供商，且提供一键隐藏全部 AI 界面的开关。支持交互式 rebase、本地 PR、worktree 管理等深度 git 工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三大托管平台 PR 生命周期管理与离线本地 PR
- AI 提交信息、迭代式 AI 评审与 CI 调试
- 编码代理在隔离 worktree/容器中运行并可审查每次编辑
- 双向 MCP：接入自有服务器或以只读方式暴露仓库给 Claude Desktop/Cursor

## 适用场景

- 在应用内完成跨平台 PR 评审、合并与 CI 跟踪
- 用 AI 生成提交信息与 PR 描述
- 将任务交给编码代理并在隔离环境中审查其产出
- 键盘驱动的日常 Git 操作工作流

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  An AI-native, keyboard-first Git desktop client
> L20: AI runs through commits, reviews, and CI debugging, with the provider you
> L59: - **Coding agents with guardrails**: hand tasks to

## 星数曲线

```mermaid
xychart-beta
    title "theBGuy/GitDesktop 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-05"]
    y-axis "stars" 237 --> 258
    line [242, 238, 247, 248, 249, 251, 252, 253, 254, 256, 257]
```

2026-11-02 242 → 2026-12-05 257（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `a915025198bc` · [字段定义](../../DATASET.md)*
