# agent-sh/computer-use-linux

⭐ 1,003 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/agent-sh/computer-use-linux) · 个人维护

**给 AI agent 提供 Linux 桌面控制的 MCP 服务器与 CLI**

Rust 编写的 MCP 服务器与 CLI，提供三个二进制：主服务器/CLI、COSMIC Wayland helper 与点击穿透的活动指示器。供 Claude Code、Codex、Pi、Hermes 等 MCP host 调用，能力覆盖 AT-SPI 语义树读取、窗口枚举与聚焦、截图、点击/拖拽/滚动/输入、语义 accessibility 操作与批量调用。支持 GNOME、KDE、Hyprland、Sway 等 Wayland 合成器与 X11；预编译 x86_64/aarch64 二进制要求 glibc 2.28+，旧系统可从源码构建。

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

- 通过 AT-SPI 语义选择器定位元素，支持点击、输入与 set_value 等操作
- compositor 感知的窗口注册表，覆盖 GNOME/KWin/Hyprland/niri/i3/labwc 等后端
- doctor 命令输出结构化 JSON 就绪报告，含阻塞项与建议步骤
- run_batch 单次调用串行执行最多 100 个桌面工具调用

## 适用场景

- 让编码 agent 操作本地 Linux 桌面完成 GUI 任务
- 在 Wayland 会话中为 agent 提供截图与窗口控制
- 通过语义 accessibility 树替代纯坐标点击驱动桌面应用

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L2:  Native Linux desktop control for AI agents over MCP, Pi native tools, and CLI.
> L15: `computer-use-linux` gives AI agents real, structured control of a local Linux desktop: semantic AT-SPI accessibili
> L47: `computer-use-linux` is a Rust MCP server and CLI for Linux desktop control. It ships three binaries: the main `com

## 星数曲线

```mermaid
xychart-beta
    title "agent-sh/computer-use-linux 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 814 --> 1014
    line [830, 844, 849, 863, 871, 881, 889, 895, 899, 903, 907, 912, 916, 920, 928, 946, 952, 955, 961, 965, 972, 980, 983, 989, 992, 998, 998]
```

2026-11-08 830 → 2026-12-08 998（+168）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `0696029b8ecc` · [字段定义](../../DATASET.md)*
