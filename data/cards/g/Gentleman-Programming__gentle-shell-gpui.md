# Gentleman-Programming/gentle-shell-gpui

⭐ 680 · Rust · 推送 2026-12-13 · [GitHub](https://github.com/Gentleman-Programming/gentle-shell-gpui) · [官网](https://gentlemanprogramming.com/gentle-shell-desktop/) · 组织维护

**AI 编码 agent 的原生桌面工作区：终端、文件、Git 同窗协作**

用 Rust + GPUI 构建的桌面应用，作为 Gentle Shell 编码 agent 的原生宿主：每个 agent 标签页通过 RPC 协议与 `gentle-shell --mode rpc` 通信，不重新实现 Shell 本体。提供平铺窗格、真实 PTY 终端、Git 暂存/提交/分支图、Generative UI 面板（图表/表格/表单，可回传编辑）、应用内浏览器与移动/Android 模拟器。Agent 运行在 gentle-shell-server 上，应用关闭后继续运行，可经 SSH/Tailscale 从手机访问。macOS 安装包未公证需手动放行，Linux 依赖 WebKitGTK 4.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 agent 标签页经 Pi RPC 协议驱动 Gentle Shell，扩展与权限原样运行
- 平铺窗格、leader key 与可自定义 keymap.json 的快捷键体系
- Generative UI：agent 在会话中绘制图表/表格/表单，用户编辑后回传
- agent 运行于 gentle-shell-server，经 tailnet 支持手机端访问与锁屏审批

## 适用场景

- 在原生窗口中同时管理多个编码 agent、终端与文件
- 用 agent 生成并就地编辑架构图、表格与清单面板
- agent 在远程机器或容器中运行，从手机查看会话并审批

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  The Gentle Shell desktop app: a native workspace for AI coding agents, with your terminals, files, Git and previews
> L58: The app does not reimplement Gentle Shell. Each agent tab starts `gentle-shell --mode rpc` and talks to it over Pi'
> L153: - **Providers (🔑)**: sign in with a subscription or an API key from the app, as `/login` does.

## 星数曲线

```mermaid
xychart-beta
    title "Gentleman-Programming/gentle-shell-gpui 星数(近 6 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 124 --> 730
    line [174, 408, 597, 648, 670, 680]
```

2026-12-07 174 → 2026-12-14 680（+506）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `d0f53b773a26` · [字段定义](../../DATASET.md)*
