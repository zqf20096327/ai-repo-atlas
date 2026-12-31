# agent-sh/computer-use-linux

⭐ 1,183 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/agent-sh/computer-use-linux) · 个人维护

**让 AI agent 通过 MCP/CLI 控制本地 Linux 桌面**

Rust 实现的 MCP server 与 CLI，为 AI agent 提供本地 Linux 桌面的结构化控制：AT-SPI 语义无障碍树、有界截图、按合成器适配的窗口定位（GNOME/KDE/Hyprland/Sway 等）、Wayland/X11 输入合成，以及操作后同轮返回截图与树的可验证机制。提供 doctor 就绪报告与 setup 工具；预编译 x86_64/aarch64 二进制要求 glibc 2.28+，旧系统可从源码构建。该 crate 从 codex-desktop-linux 拆出。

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

- Rust MCP server + CLI，三二进制交付（主服务/COSMIC 辅助/屏幕指示器）
- Wayland 原生支持：/dev/uinput、RemoteDesktop portal、grim 截图等多路径
- 语义选择器优先的点击/设值，操作后同轮返回截图与更新树
- doctor 输出结构化 JSON 就绪报告（平台/portal/AT-SPI/输入）

## 适用场景

- 让 Claude Code/Codex 等编程 agent 操作 Linux 桌面完成 GUI 任务
- 构建语音驱动的桌面自动化应用（如 Softfall）
- 为隔离环境中运行的 agent 提供桌面控制后端
- 对无障碍树做语义级点击与文本输入而非像素坐标

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: `computer-use-linux` gives AI agents real, structured control of a local Linux desktop: semantic AT-SPI accessibili
> L57: `computer-use-linux` is a Rust MCP server and CLI for Linux desktop control. It ships three binaries: the main `com
> L67: The crate was extracted from `codex-desktop-linux` (the Linux distribution of Codex Desktop), which bundles this ba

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e42a7180f362` · [字段定义](../../DATASET.md)*
