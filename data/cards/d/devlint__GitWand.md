# devlint/GitWand

⭐ 207 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/devlint/GitWand) · [官网](https://gitwand.app) · 个人维护

**桌面 Git 客户端：确定性引擎自动解冲突，AI 功能可选**

基于 Tauri 2 + Rust + Vue 3 的本地优先 Git 桌面客户端，覆盖 macOS/Linux/Windows。日常功能包括变更暂存、Git Tree 历史视图、堆叠分支、PR 评审（支持六个代码托管平台）、worktree 环境管理与多仓库收件箱。核心机制是确定性冲突解决引擎：12 个模式中 8 个自动应用，仅剩需人工决策的 hunk 留给用户，并附置信度与决策轨迹。同一引擎以库、CLI、MCP server 与 VS Code 扩展分发。AI 功能全部可选，须用户显式选择提供方，非本地端点需批准。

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

- 8 个确定性模式自动解 trivial 冲突，复杂 hunk 交还用户并附解释
- Conflict Predictor 用 git merge-tree 预演合并
- 桌面、CLI、@gitwand/core 库、MCP server、VS Code 扩展五种形态
- AI 端点须逐个批准，CLI agent 以受限权限运行

## 适用场景

- 合并/rebase 时让工具自动处理无需决策的冲突
- 在图形界面完成六个托管平台的 PR 评审与合并
- 为 AI agent 创建隔离 worktree 并在完成后合回
- 多仓库场景集中查看待处理的 PR 与冲突

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L27: GitWand is a desktop Git client for macOS, Linux and Windows, built with Tauri 2, Rust and Vue 3. It covers the dai
> L29: It is local-first: no account is required, nothing leaves your machine unless you connect a forge or an AI provider
> L112: AI features use the provider you choose: Claude API, any OpenAI-compatible endpoint, Ollama, or a local CLI agent 

## 星数曲线

```mermaid
xychart-beta
    title "devlint/GitWand 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 198 --> 208
    line [199, 200, 199, 201, 202, 204, 205, 206, 207, 207]
```

2026-11-24 199 → 2026-12-23 207（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `307243de0dbb` · [字段定义](../../DATASET.md)*
