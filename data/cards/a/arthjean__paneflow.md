# arthjean/paneflow

⭐ 120 · Rust · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/arthjean/paneflow) · [官网](https://paneflow.dev) · 个人维护

**面向编码 agent 的原生终端复用器：并行运行并接管 agent 会话**

用 Rust 与 GPUI 构建、基于 libghostty-vt 终端引擎的原生终端复用器，面向编码 agent：以标签页与分格组织项目，在同一界面并行运行多个 CLI agent，关闭应用后由独立宿主进程保持会话存活。提供 Changes 差异视图（对比 HEAD）、带 Git 标记的集成编辑器、活动跟踪与注意力提示，auto-submit 默认关闭且需显式开启。paneflow CLI 支持脚本或 agent 读取、监控、控制任意窗格，并可将 MCP 条目卸载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并行运行任意 CLI agent，关闭应用后会话由宿主进程保活
- paneflow CLI：read/search/send/ask/do，agent 可读取与驱动其他窗格
- Changes 视图对比 HEAD 差异，集成编辑器带 Git 标记与冲突解决
- integrations install 为 Claude Code/Codex 安装 hooks 与 paneflow-conductor 技能

## 适用场景

- 在多个 worktree 中并行运行多个编码 agent 并跟踪其状态
- 让一个 agent 读取另一个 agent 窗格输出，避免手动复制滚动缓冲
- 在原生界面审查 agent 产生的 diff 并按块回退修改
- 用 flow.toml 声明式编排多窗格工作区任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: Paneflow is a native terminal multiplexer for coding agents. Run agents in parallel, keep their sessions running wh
> L16: Paneflow runs locally: agents are ordinary CLI processes in ordinary terminals and connect to their own model provi
> L65: The `paneflow` CLI lets a script or an agent read, monitor, and control the panes you are watching. `send` pre-fill

## 星数曲线

```mermaid
xychart-beta
    title "arthjean/paneflow 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-30", "2026-12-31"]
    y-axis "stars" 102 --> 121
    line [103, 105, 107, 108, 109, 112, 113, 115, 117, 118, 119, 120]
```

2026-12-02 103 → 2026-12-31 120（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4660abaf48b9` · [字段定义](../../DATASET.md)*
