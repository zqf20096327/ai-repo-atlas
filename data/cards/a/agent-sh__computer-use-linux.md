# agent-sh/computer-use-linux

⭐ 1,138 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/agent-sh/computer-use-linux) · 组织维护

**给 Linux 上的 AI agent 提供桌面控制的 MCP 服务器与 CLI**

Rust 编写的 MCP 服务器与 CLI，使 AI agent 获得对本地 Linux 桌面的结构化控制：读取语义 AT-SPI 无障碍树、截屏、按合成器感知方式定位窗口、合成 Wayland/X11 输入，并在操作后单轮返回验证截图与树。支持 GNOME、KDE Plasma、Hyprland、niri、COSMIC、i3、Sway、labwc 等 wlroots 合成器及 X11/EWMH。提供 doctor 就绪报告与 setup 命令，经 npm、cargo、源码脚本及 Claude Code/Codex/Pi 等插件通道安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 MCP 服务器/CLI 形式提供桌面观察与输入合成工具（截图、点击、拖拽、滚动、键入、语义动作）
- compositor 感知的窗口定位：按序尝试 GNOME Shell 扩展、KWin DBus、hyprctl、niri IPC、i3 IPC、EWMH 等多个后端
- 语义选择器（role/name/text/states）优先，像素坐标作为备选；变更类工具同轮返回操作后截图
- doctor 输出结构化 JSON 就绪报告，含平台、portal、无障碍、窗口、输入与阻塞项

## 适用场景

- 让 MCP 客户端（Claude Code、Codex CLI、Pi 等）操作 Linux 桌面应用
- 在 Wayland 合成器上为 agent 提供可用的输入与截屏通道
- 通过语义无障碍树让 agent 点击控件而非依赖坐标猜测

## 场景标签

`GUI 自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L2:  Native Linux desktop control for AI agents over MCP, Pi native tools, and CLI.
> L15: `computer-use-linux` gives AI agents real, structured control of a local Linux desktop: semantic AT-SPI accessibili
> L47: `computer-use-linux` is a Rust MCP server and CLI for Linux desktop control. It ships three binaries: the main `com

## 星数曲线

```mermaid
xychart-beta
    title "agent-sh/computer-use-linux 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 907 --> 1159
    line [928, 946, 952, 955, 961, 965, 972, 980, 983, 989, 992, 998, 1003, 1014, 1021, 1024, 1026, 1028, 1051, 1069, 1087, 1093, 1107, 1111, 1125, 1127, 1138]
```

2026-11-25 928 → 2026-12-24 1,138（+210）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ddf8b8a40b91` · [字段定义](../../DATASET.md)*
