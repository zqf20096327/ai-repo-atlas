# devlint/GitWand

⭐ 207 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/devlint/GitWand) · [官网](https://gitwand.app) · 个人维护

**给开发者的桌面 Git 客户端：自动消解无需决策的合并冲突**

基于 Tauri 2 + Rust + Vue 3 的跨平台桌面 Git 客户端，覆盖日常流程（变更、历史、分支、同步、PR），核心是一个确定性冲突解决引擎：合并/rebase/cherry-pick 停止时，自动解决无需人工决策的 hunk，其余带置信度与决策轨迹交还用户。同一引擎以库（@gitwand/core）、CLI、MCP server 和 VS Code 扩展分发。本地优先，无账户要求；AI 功能全部可选（提交信息、hunk 级审查、冲突解决建议等），支持 Claude API、OpenAI 兼容端点、Ollama 或本地 CLI agent。通过 Releases 安装包或 brew 安装。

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

- 确定性冲突引擎：12 个模式中 8 个自动应用，附带置信度与决策轨迹
- 格式感知合并（JSON、YAML、lockfile、Vue、Cargo、Dockerfile 等）与 Conflict Predictor 预演合并
- 同一引擎分发为库、CLI、MCP server 与 VS Code 扩展
- AI 功能可选：支持 Claude API、OpenAI 兼容端点、Ollama 及本地 CLI agent

## 适用场景

- 让琐碎的合并冲突自动解决，只处理真正需要决策的 hunk
- 一站式管理 stacked branches、worktree 环境与跨仓库工作区
- 在桌面端浏览、审查并合并六个主流 forge 的 Pull Request
- 把 AI agent 任务隔离在独立 worktree 中运行并合并回主分支

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L27: GitWand is a desktop Git client for macOS, Linux and Windows, built with Tauri 2, Rust and Vue 3. It covers the dai
> L29: It is local-first: no account is required, nothing leaves your machine unless you connect a forge or an AI provider
> L112: AI features use the provider you choose: Claude API, any OpenAI-compatible endpoint, Ollama, or a local CLI agent 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `f95d0944fe8c` · [字段定义](../../DATASET.md)*
