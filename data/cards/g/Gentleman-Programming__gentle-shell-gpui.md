# Gentleman-Programming/gentle-shell-gpui

⭐ 898 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Gentleman-Programming/gentle-shell-gpui) · [官网](https://gentlemanprogramming.com/gentle-shell-desktop/) · 个人维护

**AI 编码 agent 的原生桌面工作区：多机管理、平铺面板与生成式 UI**

基于 Rust + GPUI 的桌面应用，为 Gentle Shell 编码 agent 提供原生宿主环境。每个 agent 标签页以 `gentle-shell --mode rpc` 启动并通过 Pi RPC 协议通信，不重实现 agent 本身。功能包括：跨多台机器的 Command center 统一收发消息、Hyprland 风格平铺面板、文件/Git/终端集成、流式对话与工具卡片、生成式 UI（图表/表单/画布）、内置浏览器与移动/模拟器预览，以及通过 gentle-shell-server 实现的远程会话与手机 Web 应用。提供 macOS/Windows/Linux 下载与源码构建。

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

- 每个标签页经 RPC 协议连接 Gentle Shell，agent 功能在终端与桌面保持一致
- Command center 汇总本机与远程机器的全部会话，统一作答
- 生成式 UI：agent 可在对话中输出可编辑的图表、表单与面板
- agent 运行于 gentle-shell-server，应用关闭后会话继续

## 适用场景

- 在多个项目与多台机器上并行管理编码 agent 会话
- 在原生窗口中同时查看对话、终端、文件与 Git 变更
- 通过手机在 tailnet 内远程查看并批准 agent 的提问

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  The Gentle Shell desktop app: a native workspace for AI coding agents, with your terminals, files, Git and previews
> L82: The app does not reimplement Gentle Shell. Each agent tab starts `gentle-shell --mode rpc` and talks to it over Pi'
> L205: Agents run in `gentle-shell-server`, not in the window: close the app, sleep the laptop, and they keep working. Re

## 星数曲线

```mermaid
xychart-beta
    title "Gentleman-Programming/gentle-shell-gpui 星数(近 24 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 102 --> 970
    line [174, 408, 597, 648, 670, 680, 688, 697, 705, 743, 760, 764, 774, 783, 792, 802, 815, 825, 834, 841, 886, 892, 898, 898]
```

2026-12-07 174 → 2027-01-02 898（+724）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `bb121e7e97fe` · [字段定义](../../DATASET.md)*
