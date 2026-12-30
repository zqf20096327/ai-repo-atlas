# Helvesec/rmux

⭐ 2,737 · Rust · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/Helvesec/rmux) · [官网](https://rmux.io) · 组织维护

**Rust 编写的跨平台终端复用器，可从代码驱动 CLI/TUI 应用**

以 Rust 实现的异步终端复用引擎，覆盖 90+ 条 tmux 命令，原生运行于 Linux、macOS 与 Windows（无需 WSL）。可作为独立 CLI 使用，也可通过类型化 Rust SDK（rmux-sdk）嵌入应用，创建会话、控制面板、读取输出并等待终端状态；提供 Ratatui 部件、实验性端到端加密的浏览器终端共享（Web Share），以及本地守护进程架构。另提供 Claude Teammate 模式，在本机 tmux 环境下运行 Claude Code。通过 Homebrew、WinGet、Scoop、APT、DNF、Nix、Cargo 及直接下载分发，MIT/Apache-2.0 双许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 90+ tmux 命令的兼容命令面，配专项兼容测试
- 类型化 Rust SDK：创建会话、控制面板、读取输出、等待终端状态
- 原生 Linux/macOS/Windows 后端，无需 WSL
- 实验性 Web Share：浏览器端到端加密共享终端

## 适用场景

- 在 Windows/Linux/macOS 上用统一 CLI 管理终端会话与面板
- 从 Rust 代码自动化驱动 CLI 或 TUI 应用
- 在浏览器中共享本地终端给他人查看
- 在本地工作区以 tmux teammate 模式运行 Claude Code

## 场景标签

 · 领域:开发者工具/终端

## 证据(README 行号)

> L38: RMUX is an async, typed terminal multiplexer engine written in Rust. It implements 90+ `tmux` commands and runs nat
> L44: - **Rust SDK:** create sessions, control panes, read output and wait for terminal state.

## 星数曲线

```mermaid
xychart-beta
    title "Helvesec/rmux 星数(近 22 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2707 --> 2743
    line [2710, 2711, 2713, 2715, 2714, 2715, 2718, 2719, 2721, 2722, 2724, 2725, 2728, 2730, 2731, 2732, 2735, 2736, 2738, 2739, 2740, 2737]
```

2026-12-01 2,710 → 2026-12-30 2,737（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `99586f9e0c8c` · [字段定义](../../DATASET.md)*
