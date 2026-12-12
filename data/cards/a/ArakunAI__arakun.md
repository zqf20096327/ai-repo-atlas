# ArakunAI/arakun

⭐ 5 · Rust · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/ArakunAI/arakun) · [官网](https://arakun.ai) · 组织维护

**给开发者的原生桌面应用：集中管理多个编码 agent 会话**

用 Rust 与 GPUI 编写的原生桌面应用，把多个编码 agent 的会话、终端、浏览器标签、GitHub 面板放在同一个窗口。每个会话自动获得独立 git worktree 与分支以隔离文件改动；通过 arakun 命令行让 agent 打开页面、读取终端、运行项目检查并生成 GitHub 审阅草稿；Dynamic Island、Inbox 与手机端通知会话状态。应用本身不内置 agent，需单独安装并登录 Claude Code、Codex 等命令行工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 8 种编码 agent：Claude Code、Droid、OpenCode、Codex、Devin、Cursor、Antigravity、Workers AI
- 每个会话独立 git worktree 与分支，避免相互改动文件
- arakun 命令行允许 agent 操作浏览器页面、读取终端、运行项目检查
- GPU 渲染的 Rust 原生应用，非 web view，带键盘优先的 palette

## 适用场景

- 在同一个窗口并行管理多个编码 agent 会话
- 让不同任务在各自 git worktree 中互不干扰
- 无显示器的远程服务器上通过 arakun server 运行会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **One native window for your coding agents.**
> L31: - **Many agents, one place.** Claude Code, Droid, OpenCode, Codex, Devin, Cursor, Antigravity and Workers AI
> L117: Arakun does not bundle the agents. Install the ones you want to use:

## 星数曲线

```mermaid
xychart-beta
    title "ArakunAI/arakun 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-12"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-06 5 → 2026-12-12 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `80eaf947bba4` · [字段定义](../../DATASET.md)*
