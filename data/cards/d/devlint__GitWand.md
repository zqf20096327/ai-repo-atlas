# devlint/GitWand

⭐ 211 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/devlint/GitWand) · [官网](https://gitwand.app) · 个人维护

**面向开发者的桌面 Git 客户端：确定性模式自动解决无需人工决策的合并冲突**

基于 Tauri 2 + Rust + Vue 3 的 macOS/Linux/Windows 桌面 Git 客户端，覆盖暂存提交、历史（Git Tree 图、组合 diff、引导式 bisect）、分支重写（堆叠分支一键 restack、交互式 rebase）、PR 审查（支持六种代码托管平台）与多仓库工作台。核心是确定性冲突解决引擎：12 个模式中 8 个自动应用，处理琐碎 hunk，其余交还用户并附置信度与决策轨迹；同一引擎以库、CLI、MCP server 与 VS Code 扩展形式发布。本地优先，无需账号；提交前本地 secrets 扫描。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个冲突模式注册表，8 个确定性自动应用，每个 hunk 有置信度与决策轨迹
- Conflict Predictor 用 git merge-tree 预演合并，只停在需要人的 hunk
- 同一引擎发布为 @gitwand/core 库、CLI、MCP server 和 VS Code 扩展
- worktree 即环境：AI 任务在独立 worktree 中运行，完成后经预览合回

## 适用场景

- 在合并/变基中自动消化机械性冲突，只人工裁决真正的分歧
- 多仓库日常：分支堆叠维护、PR 审查、跨仓库待办收件箱
- 隔离运行 AI 编码 agent 并将其产出合回主分支
- 提交前本地扫描暂存 diff 中的密钥与 token

## 场景标签

`代码审查` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L27: GitWand is a desktop Git client for macOS, Linux and Windows, built with Tauri 2, Rust and Vue 3. It covers the dai
> L29: It is local-first: no account is required, nothing leaves your machine unless you connect a forge or an AI provider
> L110: ### AI, optional and explicit

## 星数曲线

```mermaid
xychart-beta
    title "devlint/GitWand 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 200 --> 212
    line [201, 202, 204, 205, 206, 207, 208, 209, 210, 211]
```

2026-12-03 201 → 2027-01-01 211（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `ae65eafa2860` · [字段定义](../../DATASET.md)*
