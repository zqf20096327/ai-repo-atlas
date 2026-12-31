# jonasporto/pwt

⭐ 16 · Shell · MIT · 推送 2026-12-30 · [GitHub](https://github.com/jonasporto/pwt) · [官网](https://jonasporto.github.io/pwt/) · 个人维护

**给多项目/多 agent 开发者管理 Git worktree 的 CLI**

基于 Git worktree 的命令行工作流工具，为每个 worktree 提供机器级端口分配（$PWT_PORT）、稳定的编辑器路径（pwt use 符号链接）、setup 钩子与 .env 复制、后台服务器守护与任务等待、全机端口注册表与冲突标记。通过 Pwtfile 定义项目级生命周期钩子，使 Claude Code、Codex、Cursor 等 agent 工具创建的 worktree 落到同一套就绪检出上。依赖 git，可选 fzf/lsof/node/perl/jq。提供 Homebrew/npm/bun/curl 安装途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 机器级端口分配与全机端口注册表（pwt ports，冲突标记）
- Pwtfile 项目级生命周期钩子，一次定义供各 agent 工具共用
- pwt adopt 可登记其他工具已创建的 worktree
- pwt gateway/router 提供稳定 URL 与按需启停服务器

## 适用场景

- 同一仓库上多个 agent/多人并行改动时的 worktree 隔离管理
- 多分支同时跑开发服务器时避免端口冲突
- 让 agent 工具按统一流程创建带端口与配置的 worktree

## 场景标签

 · 领域:开发者工具/git 工作流

## 证据(README 行号)

> L63: ## One setup, every agent
> L68: Pwtfile and every tool lands on the same ready checkout, with its own port,

## 星数曲线

```mermaid
xychart-beta
    title "jonasporto/pwt 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-02 16 → 2026-12-31 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `d87704bddb00` · [字段定义](../../DATASET.md)*
