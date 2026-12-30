# devlint/GitWand

⭐ 210 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/devlint/GitWand) · [官网](https://gitwand.app) · 组织维护

**带确定性冲突自动解决引擎的桌面 Git 客户端（Tauri 2 + Rust）**

面向 macOS/Linux/Windows 的本地优先 Git 桌面客户端，覆盖日常变更、历史、分支、同步与 PR 工作流。核心是确定性冲突解决引擎：merge/rebase/cherry-pick 停止时，自动解决无需决策的 hunk（12 个模式中 8 个自动应用），其余给出置信度、解释与决策轨迹，并提供合并前模拟的 Conflict Predictor。同一引擎以库、CLI、MCP server 与 VS Code 扩展分发。所有 AI 功能可选且需明确授权，无账户要求，数据不出本机。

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

- 8 个确定性模式自动解决平凡冲突，其余 hunk 给出解释与决策轨迹
- Conflict Predictor 用 git merge-tree 预演合并，只停在需要人工的 hunk
- 同一引擎提供 @gitwand/core 库、CLI、MCP server 与 VS Code 扩展
- 支持 GitHub/GitLab/Bitbucket/Azure DevOps/Gitea/Forgejo 的 PR 审查与合并

## 适用场景

- 合并/变基时自动处理无需决策的冲突 hunk
- 跨多个仓库管理 PR、issue 与待办事项
- 在隔离 worktree 中运行 AI agent 并合并回其产出
- 通过 MCP server 让 AI agent 调用冲突解决引擎

## 场景标签

 · 领域:开发者工具/版本控制

## 证据(README 行号)

> L27: GitWand is a desktop Git client for macOS, Linux and Windows, built with Tauri 2, Rust and Vue 3. It covers the dai
> L29: It is local-first: no account is required, nothing leaves your machine unless you connect a forge or an AI provider
> L112: AI features use the provider you choose: Claude API, any OpenAI-compatible endpoint, Ollama, or a local CLI agent 

## 星数曲线

```mermaid
xychart-beta
    title "devlint/GitWand 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 198 --> 211
    line [199, 201, 202, 204, 205, 206, 207, 208, 209, 210]
```

2026-12-01 199 → 2026-12-30 210（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `b5bd0650e3ae` · [字段定义](../../DATASET.md)*
