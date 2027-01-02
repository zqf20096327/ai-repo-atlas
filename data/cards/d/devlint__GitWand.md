# devlint/GitWand

⭐ 213 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/devlint/GitWand) · [官网](https://gitwand.app) · 组织维护

**面向开发者的原生 Git 客户端：冲突自动消解与 AI agent 工作区**

基于 Tauri 2 + Rust + Vue 3 的桌面 Git 客户端（macOS/Linux/Windows），覆盖日常 Git 工作流：变更提交、Git Tree 历史、堆叠分支、PR 评审（GitHub/GitLab/Bitbucket 等）、worktree 与多仓库收件箱。核心为确定性冲突消解引擎：合并前用 git merge-tree 模拟预测冲突，自动处理无需人工决策的 hunk，其余给出置信度与解释。支持可选 AI 功能：Commit Review、AI 冲突建议、自然语言提交搜索。同一引擎以 @gitwand/core、CLI、MCP server 和 VS Code 扩展发布。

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

- 确定性冲突引擎：8 种模式自动消解琐碎 hunk，其余附带置信度与决策轨迹
- Conflict Predictor：合并前模拟，仅在实际需要人工的 hunk 停下
- Workspace：每任务独立分支与文件夹，支持 Claude Code/Codex/OpenCode 等 agent 并行
- 本地优先：无需账号，AI 功能全部可选，遥测可关闭

## 适用场景

- 与多个 coding agent 并行开发时提前发现任务间冲突
- 减少 trivial 合并冲突的人工介入
- 一站式管理分支、PR 评审与跨仓库待办

## 场景标签

 · 领域:开发者工具/Git

## 证据(README 行号)

> L6:  A native, open-source Git client that shows conflicts before the merge, and resolves the ones that don't need you
> L39: GitWand is a desktop Git client for macOS, Linux and Windows, built with Tauri 2, Rust and Vue 3. It covers the dai
> L41: It is local-first: no account is required, your code stays on your machine unless you connect a forge, an AI provid

## 星数曲线

```mermaid
xychart-beta
    title "devlint/GitWand 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 200 --> 212
    line [201, 202, 204, 205, 206, 207, 208, 209, 210, 211, 211]
```

2026-12-04 201 → 2027-01-02 211（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `bd1a45c99836` · [字段定义](../../DATASET.md)*
