# agent-sh/computer-use-linux

⭐ 1,181 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/agent-sh/computer-use-linux) · 组织维护

**给 AI agent 提供 Linux 桌面控制的 MCP 服务器与 CLI**

Rust 编写的 MCP 服务器与 CLI，发布三个二进制：主服务器/CLI、COSMIC Wayland 助手与点击穿透活动指示器。供 MCP 宿主（Claude Code、Codex CLI、Pi、Hermes 等）读取 AT-SPI 无障碍树、截图、列举与聚焦窗口、点击/拖拽/滚动/输入文本、调用语义无障碍动作，并支持单次往返的 post-action 校验。覆盖 GNOME、KDE、Hyprland、niri、i3、Sway 等 Wayland 合成器及 X11/EWMH。预编译二进制要求 glibc 2.28+。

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

- 语义 AT-SPI 选择器优先，像素坐标兜底，动作后同往返返回截图与树
- 合成器感知的窗口定位，按序尝试多种后端并报告结果
- doctor 命令输出结构化 JSON 就绪报告
- 支持 GNOME/KDE/Hyprland/niri/COSMIC/i3/Sway/labwc 等多合成器与 X11

## 适用场景

- 让 MCP 宿主中的 agent 操作本地 Linux 桌面应用
- 通过语义选择器点击输入控件而非像素坐标
- 为隔离环境中运行的 agent 准备桌面控制后端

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
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 944 --> 1202
    line [965, 972, 980, 983, 989, 992, 998, 1003, 1014, 1021, 1024, 1026, 1028, 1051, 1069, 1087, 1093, 1107, 1111, 1125, 1127, 1138, 1144, 1152, 1158, 1171, 1181]
```

2026-12-01 965 → 2026-12-30 1,181（+216）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f233cd0202b2` · [字段定义](../../DATASET.md)*
