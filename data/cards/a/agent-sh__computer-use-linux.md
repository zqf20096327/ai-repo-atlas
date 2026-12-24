# agent-sh/computer-use-linux

⭐ 1,138 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/agent-sh/computer-use-linux) · 组织维护

**让 AI Agent 通过 MCP/CLI 结构化控制 Linux 桌面的工具**

Rust 编写的 MCP 服务器与 CLI，为 AI Agent 提供本地 Linux 桌面的结构化控制：语义 AT-SPI 无障碍树、受限截图、按合成器适配的窗口定位、Wayland/X11 输入合成，以及单次往返的动作后校验。支持 GNOME、KDE Plasma、Hyprland、niri、COSMIC、i3、Sway、labwc 等 wlroots 合成器与 X11。提供诊断 doctor 命令输出 JSON 就绪报告；预编译 x86_64/aarch64 二进制，要求 glibc 2.28 以上。该 crate 从 codex-desktop-linux 提取而来。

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

- 语义选择器（role/name/text/states）优先的点击与操作，像素坐标兜底
- compositor 感知窗口定位：GNOME 扩展、KWin DBus、hyprctl、niri IPC、i3 IPC 等多后端
- 点击穿透的活动指示层，截图时自动隐藏
- doctor 命令输出结构化 JSON 就绪报告与阻塞项

## 适用场景

- 让 Claude Code/Codex 等 Agent 通过 MCP 操作本地 Linux 桌面
- 在 Wayland 会话中为 Agent 提供窗口定位与输入能力
- 在隔离桌面环境中运行 Agent 自动化任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `383d070a236d` · [字段定义](../../DATASET.md)*
