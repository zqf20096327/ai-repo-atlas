# agent-sh/computer-use-linux

⭐ 983 · Rust · MIT · 推送 2026-12-02 · [GitHub](https://github.com/agent-sh/computer-use-linux) · 个人维护

**给 AI agent 提供 Linux 桌面结构化控制的 MCP 服务器与 CLI**

以 Rust 编写的 MCP 服务器与 CLI，提供三个二进制（主服务器/CLI、COSMIC Wayland 助手、点击穿透活动指示层）。AI agent 经 MCP、Pi 原生工具或 CLI 调用桌面控制能力：读取 AT-SPI 语义无障碍树、截屏、按合成器感知方式定位窗口、合成键盘鼠标输入，并在同一往返中返回操作后验证。覆盖 GNOME、KDE Plasma、Hyprland、niri、COSMIC、i3、Sway、labwc 等 wlroots 合成器及 X11/EWMH。预编译 x86_64/aarch64 二进制要求 glibc 2.28+，旧系统需源码构建。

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

- AT-SPI 语义选择器优先，可同轮返回操作后截图与无障碍树
- 合成器感知的窗口定位链（GNOME Shell 扩展、KWin DBus、hyprctl、niri IPC、i3 IPC 等）
- run_batch 单次调用按序执行最多 100 个桌面工具调用
- doctor 输出结构化 JSON 就绪报告，含阻断项与建议步骤

## 适用场景

- 让 Claude Code/Codex 等 MCP 宿主操控本地 Linux 桌面完成任务
- agent 按语义选择器点击界面元素而非依赖像素坐标
- 为自动化脚本截屏、定位并管理指定应用窗口

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: `computer-use-linux` gives AI agents real, structured control of a local Linux desktop: semantic AT-SPI accessibili
> L47: `computer-use-linux` is a Rust MCP server and CLI for Linux desktop control. It ships three binaries: the main `com

## 星数曲线

```mermaid
xychart-beta
    title "agent-sh/computer-use-linux 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 710 --> 1007
    line [780, 784, 734, 830, 844, 849, 863, 871, 881, 889, 895, 899, 903, 907, 912, 916, 920, 928, 946, 952, 955, 961, 965, 972, 980, 983]
```

2026-11-01 780 → 2026-12-04 983（+203）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `8a35f7967c79` · [字段定义](../../DATASET.md)*
