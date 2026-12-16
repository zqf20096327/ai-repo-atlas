# theBGuy/GitDesktop

⭐ 267 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/theBGuy/GitDesktop) · [官网](https://gitdesktop.app) · 个人维护

**键盘优先的跨平台 Git 桌面客户端，可选用 AI 辅助提交与评审**

基于 Tauri 2 与 React 19 构建的开源 Git 桌面客户端，覆盖 Windows/macOS/Linux。核心功能：任意远程的暂存、diff、分支与历史管理，GitHub/GitLab/Bitbucket 三大托管平台的 PR/MR 全流程（评审、评论、合并）、CI 面板、issue 收件箱、离线本地 PR、GitHub Actions 操控台、交互式 rebase 与 worktree 管理。AI 功能可由用户自选提供商（含本地模型），且提供开关隐藏全部 AI 界面。GitHub 访问经 gh CLI，不存储 token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GitHub/GitLab/Bitbucket 三平台 PR/MR、CI 与 issue 统一管理
- 离线本地 PR 可在任意两分支间创建，一键转正式 PR
- AI 提交信息、评审与 CI 调试，提供商可选且可整体关闭
- 所有 GitHub 访问经 gh CLI，应用不存储 token

## 适用场景

- 在一个应用内管理多个托管平台的 PR、issue 与 CI
- 在隔离 worktree/容器中运行编码 agent 并审查其改动
- 不想用浏览器完成代码评审与合并流程
- 希望 AI 功能可关、密钥不落盘的本地优先工作流

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  An AI-native, keyboard-first Git desktop client
> L11: GitDesktop is a free, open-source (Apache-2.0) Git client for Windows, macOS,
> L20: AI runs through commits, reviews, and CI debugging, with the provider you
> L21: choose (local models included). It's also optional: one switch hides every AI
> L22: surface, leaving a keyboard-first Git client.

## 星数曲线

```mermaid
xychart-beta
    title "theBGuy/GitDesktop 星数(近 16 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16"]
    y-axis "stars" 247 --> 267
    line [248, 249, 251, 252, 253, 254, 256, 257, 258, 259, 261, 262, 263, 265, 266, 266]
```

2026-11-17 248 → 2026-12-16 266（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `ae08ee74adfb` · [字段定义](../../DATASET.md)*
