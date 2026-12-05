# Helvesec/rmux

⭐ 2,715 · Rust · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/Helvesec/rmux) · [官网](https://rmux.io) · 组织维护

**给开发者的 Rust 终端复用器：从代码驱动 CLI/TUI 应用**

用 Rust 编写的异步类型化终端复用引擎，实现 90+ 条 tmux 命令，原生运行于 Linux/macOS/Windows（无需 WSL）。可作为独立 CLI 使用，也可通过 Rust SDK（rmux-sdk）嵌入 Rust 终端应用，创建会话、控制面板、读取输出并等待终端状态。附带 Ratatui 部件、实验性端到端加密 Web 分享、本地守护进程架构，以及把 Claude Code 以 tmux teammate 模式接入本地工作区的集成模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust SDK：创建会话、控制面板、读取输出、等待终端状态
- 实现 90+ tmux 命令且原生支持 Linux/macOS/Windows
- 实验性 Web 分享：浏览器共享终端，端到端加密
- Claude teammate 模式与 rmux claude install-skill 用户级技能

## 适用场景

- 用 SDK 从代码自动化操作终端程序
- 在 Windows 上不装 WSL 使用 tmux 式工作流
- 浏览器中共享本地终端会话
- 把 Claude Code 团队协作接入本地 RMUX 工作区

## 场景标签

 · 领域:开发工具/终端

## 证据(README 行号)

> L39: RMUX is an async, typed terminal multiplexer engine written in Rust. It implements 90+ `tmux` commands and runs nat
> L45: - **Rust SDK:** create sessions, control panes, read output and wait for terminal state.
> L97: Run Claude Code inside a local RMUX workspace with

## 星数曲线

```mermaid
xychart-beta
    title "Helvesec/rmux 星数(近 20 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 2666 --> 2719
    line [2675, 2670, 2694, 2695, 2694, 2695, 2694, 2695, 2696, 2697, 2699, 2700, 2701, 2703, 2704, 2707, 2710, 2711, 2713, 2715]
```

2026-11-02 2,675 → 2026-12-05 2,715（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `870847205774` · [字段定义](../../DATASET.md)*
