# lyfuci/ai-terminal-manager

⭐ 20 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/lyfuci/ai-terminal-manager) · [官网](https://pypi.org/project/ai-terminal-manager/) · 个人维护 · 中文 README

**在 tmux 内统一管理多个 AI CLI 会话历史的工具**

面向在 Linux/WSL2/服务器 tmux 中同时开多个 AI CLI 会话的开发者：把 12 个 AI CLI（Claude Code/Codex/Gemini CLI/opencode/Pi 等）的本地会话文件合并为一个可模糊搜索的列表，选定 pane 后以 --resume 恢复；提供常驻左侧栏列出运行中的 pane 并可 swap-pane 切换；附带安装 tmux-resurrect/continuum 实现重启后恢复，以及 cgroup 内存门控、卡顿检测与系统调优命令。仅读取本地文件，无 Electron、无常驻守护进程，Python ≥3.11 零运行时依赖。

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

- 合并 12 个 AI CLI 的会话历史为单一列表，支持模糊搜索与指定 pane --resume
- 常驻 tmux 左侧栏列出运行中的 pane，swap-pane 切换不中断进程
- cgroup 内存门控启动 AI CLI（memory.max 默认 35% RAM、4G 下限）
- atm install 一键写入键绑定并经 tpm 安装 tmux-resurrect + continuum

## 适用场景

- 在服务器上 SSH 开发时管理多个 Claude Code/Codex 会话
- 重启机器后按需恢复昨天的 AI 会话
- 为同时运行的 AI CLI 设置内存上限防止耗尽资源

## 场景标签

 · 领域:开发者工具/终端会话管理

## 证据(README 行号)

> L19: The one thing missing is a layer that treats **AI sessions as first-class citizens**. atm is that layer and nothing
> L33: **It is** a tmux session manager for AI CLIs (Claude Code / Codex / Pi / Gemini CLI / opencode / Antigravity CLI / 
> L35: 1. merge the session history of all twelve CLIs into **one list**, fuzzy-search it, and **drop a session into the

## 星数曲线

```mermaid
xychart-beta
    title "lyfuci/ai-terminal-manager 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-26 20 → 2026-12-25 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `75874f41d66d` · [字段定义](../../DATASET.md)*
