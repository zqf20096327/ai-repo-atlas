# agent-sh/computer-use-linux

⭐ 1,107 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/agent-sh/computer-use-linux) · 组织维护

**为 AI agent 提供对 Linux 桌面的原生控制（MCP 服务器和 CLI）**

一个基于 Rust 的 MCP 服务器和 CLI，为 AI agent 提供对 Linux 桌面的结构化控制：语义化 AT-SPI 无障碍树、有限截图、compositor 感知的窗口定位、Wayland/X11 输入合成以及单次往返操作后验证。它支持多个 compositors，包括 GNOME、KDE Plasma、Hyprland、niri、COSMIC、i3、Sway、labwc 以及其他 wlroots compositors 和 X11。它通过 Claude Code/Codex CLI 的插件、Pi 原生工具、Hermes Agent 以及任何 stdio MCP 客户端进行集成。提供 crates.io 和 npm 包，并包含针对 x86_64/aarch64 的预构建二进制文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust MCP 服务器和 CLI，支持 GNOME、KDE、Hyprland、niri、COSMIC、i3、Sway、labwc、wlroots 和 X11
- 基于 AT-SPI 的语义元素选择器和操作（点击、类型检查、set_value），具备操作后验证功能
- compositor 感知的窗口注册表：GNOME Shell 扩展、KWin DBus、hyprctl、niri IPC、i3 IPC 等
- 基于 MCP 的工具：截图、点击、拖拽、滚动、按键输入、批量调用、可选 shell/REPL 工具

## 适用场景

- 让 AI agent 通过语义化无障碍选择器点击/输入/操作 Linux 桌面应用
- 在 Wayland/X11 上自动化基于 GUI 的工作流（窗口定位、截图、输入）
- 为 agent 工作流提供结构化的桌面就绪度诊断（doctor）

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L2:  Native Linux desktop control for AI agents over MCP, Pi native tools, and CLI.
> L15: `computer-use-linux` gives AI agents real, structured control of a local Linux desktop: semantic AT-SPI accessibili
> L47: `computer-use-linux` is a Rust MCP server and CLI for Linux desktop control. It ships three binaries: the main `com

## 星数曲线

```mermaid
xychart-beta
    title "agent-sh/computer-use-linux 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 893 --> 1126
    line [912, 916, 920, 928, 946, 952, 955, 961, 965, 972, 980, 983, 989, 992, 998, 1003, 1014, 1021, 1024, 1026, 1028, 1051, 1069, 1087, 1093, 1107]
```

2026-11-21 912 → 2026-12-20 1,107（+195）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d8285b8fc9ac` · [字段定义](../../DATASET.md)*
