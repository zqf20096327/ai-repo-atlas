# Helvesec/rmux

⭐ 2,738 · Rust · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/Helvesec/rmux) · [官网](https://rmux.io) · 组织维护

**Rust 编写的跨平台终端复用器，带 SDK 供代码驱动 CLI/TUI**

异步、带类型的终端复用器引擎，用 Rust 编写，实现 90+ 个 tmux 命令，在 Linux/macOS/Windows 原生运行（无需 WSL）。可作为独立 CLI 使用，也可嵌入 Rust 终端应用或通过 rmux-sdk 从代码创建会话、控制面板、读取输出并等待终端状态。附加机制包括：浏览器端端到端加密的 Web Share（实验性）、本地 daemon 架构、Ratatui 部件，以及运行 Claude Code teammate 模式的 `rmux claude` 命令；Python/TypeScript 包仍停留在 0.6 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 90+ tmux 兼容命令，附兼容性测试
- Rust SDK：创建会话、控制面板、读取输出、等待终端状态
- Windows/Linux/macOS 原生后端，无需 WSL
- Web Share 在浏览器共享终端，端到端加密（实验性）

## 适用场景

- 在 Windows 上原生使用 tmux 风格的会话与面板管理
- 从 Rust 代码自动化驱动 CLI/TUI 程序
- 在浏览器中共享一个正在运行的终端会话

## 场景标签

 · 领域:开发者工具/终端

## 证据(README 行号)

> L38: RMUX is an async, typed terminal multiplexer engine written in Rust. It implements 90+ `tmux` commands and runs nat
> L44: - **Rust SDK:** create sessions, control panes, read output and wait for terminal state.
> L91: Run Claude Code inside a local RMUX workspace with

## 星数曲线

```mermaid
xychart-beta
    title "Helvesec/rmux 星数(近 23 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2711 --> 2742
    line [2713, 2715, 2714, 2715, 2718, 2719, 2721, 2722, 2724, 2725, 2728, 2730, 2731, 2732, 2735, 2736, 2738, 2739, 2740, 2737, 2740, 2738, 2738]
```

2026-12-04 2,713 → 2027-01-02 2,738（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `88b08a3e5eb1` · [字段定义](../../DATASET.md)*
