# Gentleman-Programming/gentle-shell-gpui

⭐ 648 · Rust · 推送 2026-12-11 · [GitHub](https://github.com/Gentleman-Programming/gentle-shell-gpui) · [官网](https://gentlemanprogramming.com/gentle-shell-desktop/) · 组织维护

**AI 编码 agent 的原生桌面工作区：终端/Git/预览合一面板**

基于 Rust 与 GPUI 构建的桌面应用，为 Gentle Shell 命令行 agent 提供原生宿主窗口。每个 agent 标签页通过 RPC 协议启动 `gentle-shell --mode rpc`，代理原有权限、记忆、技能与扩展机制。功能包括平铺窗格、内置 PTY 终端、文件树与 Git 图形界面、生成式 UI 面板（图表/表格/表单）、应用内浏览器、远程服务器托管 agent 与手机 Web 应用访问。提供 macOS dmg、Windows 安装包与 Linux tar.gz；Linux 需 WebKitGTK 4.1，macOS 安装包未经公证。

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

- 通过 Pi RPC 协议承载 gentle-shell agent，不重新实现其功能
- 平铺窗格布局（⌘D 分割）、leader key 与可自定义 keymap.json
- 生成式 UI：agent 在对话中绘制图表、表格、表单并可回传编辑
- agent 运行于 gentle-shell-server，关闭窗口后持续运行并可从手机访问

## 适用场景

- 在原生窗口中同时管理多个编码 agent 会话与终端
- 查看 agent 修改文件的 diff 并逐块接受或拒绝变更
- 通过 SSH/Tailscale 在手机上查看和批准 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  The Gentle Shell desktop app: a native workspace for AI coding agents, with your terminals, files, Git and previews
> L58: The app does not reimplement Gentle Shell. Each agent tab starts `gentle-shell --mode rpc` and talks to it over Pi'

## 星数曲线

```mermaid
xychart-beta
    title "Gentleman-Programming/gentle-shell-gpui 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 127 --> 695
    line [174, 408, 597, 648]
```

2026-12-07 174 → 2026-12-12 648（+474）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `2d4f7f1fc2d0` · [字段定义](../../DATASET.md)*
