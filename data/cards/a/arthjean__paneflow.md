# arthjean/paneflow

⭐ 118 · Rust · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/arthjean/paneflow) · [官网](https://paneflow.dev) · 个人维护

**面向 coding agent 的原生终端多路复用器**

用 Rust 与 GPUI 构建的原生终端复用器，面向 coding agent 工作流：以标签页与分窗组织项目，并行运行多个 CLI agent，关闭应用后经独立宿主进程保持会话存活，Changes 面板对比 checkout 与 HEAD 的 diff，Files 面板提供带 Git 标记的集成编辑器。提供 paneflow CLI 让脚本或其他 agent 读取、检索、写入任意窗格，配套 hooks、status line 与 paneflow-conductor skill 集成；文本注入与提示提交均为显式、需授权触发。GPL-3.0-or-later，提供 Linux/macOS/Windows 原生安装包。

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

- 并行运行任意 CLI agent，关闭应用后会话由宿主进程保持存活
- paneflow CLI 支持 agent 间读取窗格回滚、搜索与受限写入
- Changes 面板 diff 审阅 + 带 Git 标记的集成编辑器
- flow.toml 声明式工作区编排，提交显式且需授权

## 适用场景

- 在同一界面并行管理多个 coding agent 会话
- 让一个 agent 读取/指挥另一个 agent 的窗格而无需复制粘贴
- 审阅 agent 修改的代码 diff 并回退个别代码块
- 用 flow.toml 编排多窗格自动化流程

## 场景标签

 · 领域:开发者工具/终端

## 证据(README 行号)

> L10: Paneflow is a native terminal multiplexer for coding agents. Run agents in parallel, keep their sessions running wh
> L14: Works with any CLI agent - Claude Code, Codex, Gemini, opencode, Pi, Hermes, you name it.
> L18: Free and open source under GPL-3.0-or-later. Built with Rust and Zed's GPUI, using Ghostty's `libghostty-vt` termin

## 星数曲线

```mermaid
xychart-beta
    title "arthjean/paneflow 星数(近 12 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 99 --> 119
    line [100, 103, 105, 107, 108, 109, 112, 113, 115, 117, 118, 118]
```

2026-11-23 100 → 2026-12-22 118（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `88125f4cd443` · [字段定义](../../DATASET.md)*
