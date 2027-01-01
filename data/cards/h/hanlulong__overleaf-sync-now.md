# hanlulong/overleaf-sync-now

⭐ 21 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/hanlulong/overleaf-sync-now) · [官网](https://openecon.ai/) · 个人维护

**防止 Claude Code/Codex CLI 用过期本地副本覆盖 Overleaf 网页编辑的同步工具**

面向用 Overleaf 写论文并启用 Dropbox 同步的用户：当网页端编辑尚未同步到本地（延迟常达 10–20 分钟）时，AI agent 对本地 .tex 文件的读取或修改会基于旧副本。本工具以 PreToolUse hook 在每次 Claude Code / Codex CLI 的文件操作前查询 Overleaf 项目更新并先行拉取变更，检查约 1 秒、拉取 5–10 秒；拉取前备份本地文件，在双端均改动、项目归属不明、未登录等情况下阻止编辑并提示 agent。工作原理是读取 Overleaf 的 History API（/project/<id>/updates），仅写入有变化的文件。需要 Overleaf 付费订阅的 Dropbox 同步功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PreToolUse hook 在 agent 读写 .tex/.bib/.cls/.sty/.bst 前自动检查 Overleaf 更新
- 拉取前自动备份本地文件，双向冲突时保留两版并提示 agent 比较
- 从 Overleaf History 检测已被覆盖的网页编辑并恢复网页版本
- 提供 CLI（install/login/status/sync/uninstall）与 agent skill

## 适用场景

- 我和合作者在 Overleaf 网页端改论文，同时让 Claude Code 在本地编辑 .tex
- 团队通过各自的 Dropbox 保存项目，避免 agent 覆盖他人编辑
- 需要在本地磁盘保留论文文件（编译、脚本、图表）并用 agent 处理

## 场景标签

 · 领域:学术写作工具/开发工具链

## 证据(README 行号)

> L12: `overleaf-sync-now` asks Overleaf before the agent reads or edits a LaTeX file in a Dropbox-synced Overleaf folder,
> L14: - **It runs by itself**, as a hook in Claude Code and Codex CLI, with an agent skill and a small command-line tool.
> L98: 1. **The hook** runs before every Claude Code `Read` / `Edit` / `Write` / `Grep` / `Bash` / `PowerShell` call and e

## 星数曲线

```mermaid
xychart-beta
    title "hanlulong/overleaf-sync-now 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-02 21 → 2027-01-01 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3479ac23a385` · [字段定义](../../DATASET.md)*
