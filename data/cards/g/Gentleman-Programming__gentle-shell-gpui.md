# Gentleman-Programming/gentle-shell-gpui

⭐ 802 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Gentleman-Programming/gentle-shell-gpui) · [官网](https://gentlemanprogramming.com/gentle-shell-desktop/) · 个人维护

**运行 AI 编码 agent 的原生 Rust+GPUI 桌面工作区**

以 Rust 与 GPUI 构建的桌面应用，为编码 agent 提供原生窗口宿主：每个 agent 标签页通过 RPC 协议连接 gentle-shell 进程，不重新实现 agent 本体。窗口内集成平铺面板、终端（真实 PTY）、文件树、Git 图形化操作、生成式 UI 面板（图表/表格/表单）与应用内浏览器，agent 运行在 gentle-shell-server 上，关闭应用后仍持续运行，可通过 SSH/Tailscale 从其他设备或手机访问。macOS/Windows/Linux 提供安装包，应用未经公证需手动放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 agent 标签页经 Pi RPC 协议连接 gentle-shell，权限/记忆/review/skills 原样运行
- 平铺面板布局（类 Hyprland dwindle）、可自定义 keymap.json 的 leader key
- 生成式 UI：agent 在对话内绘制图表/表格/表单，用户编辑后回传
- agent 运行于服务端，支持多机器、手机 Web 应用与锁屏审批通知

## 适用场景

- 在一个原生窗口中同时管理终端、文件、Git 与多个编码 agent
- 需要 agent 生成的图表、表格以可视化面板呈现并可直接编辑
- 关闭笔记本后让 agent 在服务器上继续运行并从手机查看进度
- 在 WSL2、Linux VM 或容器中运行 agent 而桌面端保持原生

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  The Gentle Shell desktop app: a native workspace for AI coding agents, with your terminals, files, Git and previews
> L58: The app does not reimplement Gentle Shell. Each agent tab starts `gentle-shell --mode rpc` and talks to it over Pi'

## 星数曲线

```mermaid
xychart-beta
    title "Gentleman-Programming/gentle-shell-gpui 星数(近 16 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 112 --> 864
    line [174, 408, 597, 648, 670, 680, 688, 697, 705, 743, 760, 764, 774, 783, 792, 802]
```

2026-12-07 174 → 2026-12-24 802（+628）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ac61d072e56f` · [字段定义](../../DATASET.md)*
