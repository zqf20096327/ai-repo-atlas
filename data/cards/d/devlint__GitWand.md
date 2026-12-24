# devlint/GitWand

⭐ 207 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/devlint/GitWand) · [官网](https://gitwand.app) · 个人维护

**桌面 Git 客户端：用确定性规则自动解决无需人工裁决的合并冲突**

基于 Tauri 2、Rust 与 Vue 3 的 macOS/Linux/Windows Git 客户端，覆盖变更暂存、历史（Git Tree、组合 diff、引导式 bisect）、分支（堆叠分支一键 restack、交互式 rebase）、PR 审查（六家代码托管平台）、worktree 管理与多仓库工作区。核心机制为确定性冲突解决引擎：12 个模式中 8 个自动应用，只处理无需决策的 hunk，其余交给用户并附置信度与决策轨迹。AI 功能全部可选，需用户自行指定 provider；提交前本地密钥扫描不联网。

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

- 12 个冲突模式中 8 个确定性自动解决，其余附置信度与解释
- Conflict Predictor 用 git merge-tree 预演合并，只停在需要人工的 hunk
- 同一引擎以库、CLI、MCP server 与 VS Code 扩展分发
- 堆叠分支检测父分支变动后整栈 restack，Time Machine 提供全局撤销

## 适用场景

- 合并/rebase 时自动解决机械性冲突，只处理真正需要决策的部分
- 在 GUI 中审查和合并 GitHub/GitLab 等平台的 Pull Request
- 为 AI agent 创建隔离 worktree 并把结果合并回主分支
- 跨多仓库查看待处理的 PR、issue 与团队活动

## 场景标签

 · 领域:开发者工具/版本控制

## 证据(README 行号)

> L27: GitWand is a desktop Git client for macOS, Linux and Windows, built with Tauri 2, Rust and Vue 3. It covers the dai
> L112: AI features use the provider you choose: Claude API, any OpenAI-compatible endpoint, Ollama, or a local CLI agent 
> L159: The registry holds **12 patterns**, of which **8 auto-apply**. The other four either propose a resolution you conf

## 星数曲线

```mermaid
xychart-beta
    title "devlint/GitWand 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-24"]
    y-axis "stars" 198 --> 208
    line [199, 200, 199, 201, 202, 204, 205, 206, 207, 207]
```

2026-11-25 199 → 2026-12-24 207（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `2dda135fd4df` · [字段定义](../../DATASET.md)*
