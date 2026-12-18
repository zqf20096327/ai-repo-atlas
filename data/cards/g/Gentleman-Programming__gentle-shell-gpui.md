# Gentleman-Programming/gentle-shell-gpui

⭐ 743 · Rust · 推送 2026-12-17 · [GitHub](https://github.com/Gentleman-Programming/gentle-shell-gpui) · [官网](https://gentlemanprogramming.com/gentle-shell-desktop/) · 个人维护

**AI 编码 agent 的原生桌面工作区（Rust+GPUI）**

用 Rust 与 GPUI 构建的桌面应用，为 AI 编码 agent 提供原生工作区：每个 agent 标签通过 Pi 的 RPC 协议启动 `gentle-shell --mode rpc` 通信，终端、文件树、Git、预览位于同一窗口。功能包括平铺窗格、命令面板、Generative UI（图表/表格/表单面板）、应用内浏览器与移动/远程访问（gentle-shell-server 经 SSH 或 Tailscale 连接）。限制：RPC 宿主模式下部分终端能力不可用，旧版 Gentle Shell 无模型/token 显示。macOS 提供 dmg 安装包，Windows 提供 exe 安装程序。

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

- 通过 Pi RPC 协议托管 gentle-shell agent，界面原生重建自相同文件与事件
- 平铺窗格布局（类 Hyprland dwindle）、命令面板、可自定义 keymap.json
- Generative UI：agent 在对话中绘制图表/表格/表单，编辑回传 agent
- agent 运行于 gentle-shell-server，关闭应用后继续工作，可经手机访问

## 适用场景

- 在一个原生窗口中同时管理 agent、终端、文件与 Git
- 通过手机远程查看和审批 agent 会话
- agent 生成图表/表单面板并直接编辑回传

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  The Gentle Shell desktop app: a native workspace for AI coding agents, with your terminals, files, Git and previews
> L58: The app does not reimplement Gentle Shell. Each agent tab starts `gentle-shell --mode rpc` and talks to it over Pi'

## 星数曲线

```mermaid
xychart-beta
    title "Gentleman-Programming/gentle-shell-gpui 星数(近 10 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 118 --> 799
    line [174, 408, 597, 648, 670, 680, 688, 697, 705, 743]
```

2026-12-07 174 → 2026-12-18 743（+569）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `ffa3758428a2` · [字段定义](../../DATASET.md)*
