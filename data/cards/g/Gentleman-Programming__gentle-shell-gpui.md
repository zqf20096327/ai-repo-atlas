# Gentleman-Programming/gentle-shell-gpui

⭐ 834 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Gentleman-Programming/gentle-shell-gpui) · [官网](https://gentlemanprogramming.com/gentle-shell-desktop/) · 个人维护 · 中文 README

**面向 AI 编程 agent 的原生桌面工作区：终端/Git/预览一体**

用 Rust 与 GPUI 构建的跨平台桌面应用，为 Gentle Shell 命令行 agent 提供图形宿主：每个 agent 标签页以 `gentle-shell --mode rpc` 启动并通过 Pi 的 RPC 协议通信，模型、权限、记忆、技能等能力由 Shell 侧提供。界面提供平铺窗格、真实 PTY 终端、文件树与 Git 图形操作、流式对话与工具卡片、生成式 UI 面板、内嵌浏览器与移动/远程访问。安装方式为下载安装包；旧版 Shell 存在功能限制，应用未做公证需手动放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 agent 标签通过 RPC 协议驱动 Gentle Shell，能力与终端一致
- 平铺窗格、可自定义 leader key 与 keymap.json 的工作区管理
- 生成式 UI：图表、表格、表单面板可直接编辑并回传给 agent
- agent 运行于 gentle-shell-server，支持手机 Web 应用与远程机器访问

## 适用场景

- 在一个原生窗口里同时管理多个 AI 编程 agent 会话
- 不切窗口地查看 agent 改动的文件、diff 并提交
- 在手机上查看和批准远程机器上运行的 agent 任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  The Gentle Shell desktop app: a native workspace for AI coding agents, with your terminals, files, Git and previews
> L58: The app does not reimplement Gentle Shell. Each agent tab starts `gentle-shell --mode rpc` and talks to it over Pi'
> L26:  Your agents shouldn't live in a scrollback. gentle-shell-gpui gives Gentle Shell a native desktop home, built in R

## 星数曲线

```mermaid
xychart-beta
    title "Gentleman-Programming/gentle-shell-gpui 星数(近 19 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 108 --> 900
    line [174, 408, 597, 648, 670, 680, 688, 697, 705, 743, 760, 764, 774, 783, 792, 802, 815, 825, 834]
```

2026-12-07 174 → 2026-12-27 834（+660）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `683c0635e26e` · [字段定义](../../DATASET.md)*
