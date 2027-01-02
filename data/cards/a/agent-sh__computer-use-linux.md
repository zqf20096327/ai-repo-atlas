# agent-sh/computer-use-linux

⭐ 1,186 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/agent-sh/computer-use-linux) · 组织维护

**让 AI agent 结构化控制 Linux 桌面的 MCP 服务器与 CLI**

Rust 编写的 MCP 服务器与 CLI，向 AI agent 提供本地 Linux 桌面的结构化控制：语义 AT-SPI 无障碍树、受限截图、按合成器区分的窗口定位、Wayland/X11 输入合成与动作后同轮校验，覆盖 GNOME、KDE Plasma、Hyprland、niri、COSMIC、i3、Sway、labwc 等。提供 doctor 就绪报告与 setup 命令配置无障碍桥与窗口扩展。预编译 x86_64/aarch64 二进制要求 glibc 2.28+，旧系统需源码构建。从 codex-desktop-linux 抽取而来，本仓库为其上游。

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

- MCP 服务器暴露桌面发现、截图、点击/拖拽/滚动/键入与语义 AT-SPI 动作工具
- compositor-aware 窗口注册表按序尝试 GNOME/COSMIC/KWin/Hyprland/niri/i3/labwc/X11 等后端并报告结果
- run_batch 单次调用按序执行 1–100 个桌面工具调用
- click-through 活动指示层对人类可见、对截图隐藏

## 适用场景

- 让 Claude Code、Codex CLI、Pi 等 agent 操控本地 Linux 桌面完成打开应用、点击、输入等任务
- 为自建 MCP 客户端接入桌面控制能力
- 用 doctor 报告排查桌面无障碍与窗口控制环境是否就绪

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: `computer-use-linux` gives AI agents real, structured control of a local Linux desktop: semantic AT-SPI accessibili
> L57: `computer-use-linux` is a Rust MCP server and CLI for Linux desktop control. It ships three binaries: the main `com

## 星数曲线

```mermaid
xychart-beta
    title "agent-sh/computer-use-linux 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 963 --> 1206
    line [983, 989, 992, 998, 1003, 1014, 1021, 1024, 1026, 1028, 1051, 1069, 1087, 1093, 1107, 1111, 1125, 1127, 1138, 1144, 1152, 1158, 1171, 1181, 1183, 1186, 1186]
```

2026-12-04 983 → 2027-01-02 1,186（+203）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `99008324717a` · [字段定义](../../DATASET.md)*
