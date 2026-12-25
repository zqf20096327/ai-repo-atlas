# agent-sh/computer-use-linux

⭐ 1,144 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/agent-sh/computer-use-linux) · 组织维护

**让 AI agent 结构化控制 Linux 桌面的 MCP 服务器与 CLI**

Rust 编写的 MCP 服务器与 CLI，发布三个二进制（主服务/CLI、COSMIC Wayland helper、点击穿透活动指示层），供 MCP host、Pi 原生工具或 shell 调用。提供 AT-SPI 语义可访问性树、限定尺寸截图、按合成器选择后端的窗口定位、Wayland/X11 输入合成，以及单次往返的动作后校验；支持 GNOME、KDE、Hyprland、niri、COSMIC、i3、Sway、labwc 等 Wayland 合成器与 X11/EWMH。预编译二进制要求 glibc 2.28+，旧系统需从源码构建。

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

- Rust MCP 服务器+CLI，含 doctor 一键 JSON 就绪报告与 setup 工具
- AT-SPI 语义选择器（role/name/text/states）优先，像素坐标兜底
- 合成器感知的窗口定位：GNOME 扩展、KWin DBus、hyprctl、niri IPC、i3 IPC 等
- 批量执行 run_batch（1-100 次调用）与动作后同轮返回截图/树

## 适用场景

- 让 Claude Code/Codex 等 agent 点击、输入、截屏操作 Linux 桌面
- 自动化桌面 GUI 测试或重复操作流程
- 通过语义元素而非坐标定位应用控件
- 需要隔离桌面（agent-workspace-linux）运行 agent 任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L2:  Native Linux desktop control for AI agents over MCP, Pi native tools, and CLI.
> L15: `computer-use-linux` gives AI agents real, structured control of a local Linux desktop: semantic AT-SPI accessibili
> L57: `computer-use-linux` is a Rust MCP server and CLI for Linux desktop control. It ships three binaries: the main `com

## 星数曲线

```mermaid
xychart-beta
    title "agent-sh/computer-use-linux 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 927 --> 1163
    line [946, 952, 955, 961, 965, 972, 980, 983, 989, 992, 998, 1003, 1014, 1021, 1024, 1026, 1028, 1051, 1069, 1087, 1093, 1107, 1111, 1125, 1127, 1138, 1144]
```

2026-11-26 946 → 2026-12-25 1,144（+198）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `de278d94138b` · [字段定义](../../DATASET.md)*
