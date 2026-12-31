# agent-sh/computer-use-linux

⭐ 1,183 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/agent-sh/computer-use-linux) · 组织维护

**让 AI agent 通过 MCP/CLI 控制 Linux 桌面的工具**

以 Rust 编写的 MCP 服务器与 CLI，为 AI agent 提供对本地 Linux 桌面的结构化控制：语义 AT-SPI 无障碍树、有界截图、按合成器适配的窗口定位、Wayland/X11 输入合成，以及动作后单轮验证。支持 GNOME、KDE、Hyprland、niri、COSMIC、i3、Sway、labwc 等 wlroots 合成器及 X11。发布为 crates.io crate 与 npm 包，附带 x86_64/aarch64 预编译二进制（需 glibc 2.28+），可通过 Claude Code、Codex CLI、Pi、Hermes Agent 等 MCP 宿主接入，或直接命令行使用。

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

- Rust MCP 服务器与 CLI，三个二进制（主程序、COSMIC 助手、屏幕活动指示器）
- Wayland 输入走 /dev/uinput 或 freedesktop portal，截图走 grim/DBus/portal 多级回退
- 语义选择器优先的点击/设值，动作后同轮返回截图与更新树
- doctor 命令输出结构化 JSON 就绪报告（平台/portal/无障碍/窗口/输入）

## 适用场景

- 让 Claude Code、Codex 等 MCP 宿主代理操作 Linux 桌面应用
- 通过无障碍树语义定位元素，代替像素坐标点击
- 为 agent 提供隔离的沙箱桌面以避免触碰真实输入

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: `computer-use-linux` gives AI agents real, structured control of a local Linux desktop: semantic AT-SPI accessibili
> L57: `computer-use-linux` is a Rust MCP server and CLI for Linux desktop control. It ships three binaries: the main `com

## 星数曲线

```mermaid
xychart-beta
    title "agent-sh/computer-use-linux 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 951 --> 1204
    line [972, 980, 983, 989, 992, 998, 1003, 1014, 1021, 1024, 1026, 1028, 1051, 1069, 1087, 1093, 1107, 1111, 1125, 1127, 1138, 1144, 1152, 1158, 1171, 1181, 1183]
```

2026-12-02 972 → 2026-12-31 1,183（+211）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `98c528174b18` · [字段定义](../../DATASET.md)*
