# Gentleman-Programming/gentle-shell-gpui

⭐ 792 · Rust · 推送 2026-12-22 · [GitHub](https://github.com/Gentleman-Programming/gentle-shell-gpui) · [官网](https://gentlemanprogramming.com/gentle-shell-desktop/) · 个人维护

**AI 编程 agent 的原生桌面工作区：终端、文件、Git 一窗集成**

以 Rust + GPUI 构建的原生桌面应用，为 AI 编程 agent 提供宿主窗口：每个 agent 标签通过 RPC 协议与 gentle-shell 通信，不重新实现其逻辑。功能包括平铺面板布局、PTY 终端、Git 图形化操作与提交审查、生成式 UI（图表/表格/表单面板可直接编辑回传 agent）、应用内浏览器与移动/模拟器预览。agent 运行在独立服务端，可跨机器（SSH/Tailscale）并通过手机 Web 应用访问。macOS 未公证需手动放行，Windows 用户级安装。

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

- 每个 agent 标签以 `gentle-shell --mode rpc` 启动，经 Pi RPC 协议通信，扩展与技能原样运行
- 平铺面板（dwindle 式分割）、命令面板、可自定义 keymap.json
- 生成式 UI：图表、表格、看板、HTML 沙箱页，编辑结果回传 agent
- agent 运行于 gentle-shell-server，关窗后持续运行，支持手机端 Web Push 审批

## 适用场景

- 在一个原生窗口里同时管理多个项目的 AI 编程 agent
- 通过图形界面查看 agent 的 Git 改动并逐块审查接受
- 离开电脑后用手机查看会话状态并批准/拒绝 agent 请求

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  The Gentle Shell desktop app: a native workspace for AI coding agents, with your terminals, files, Git and previews
> L58: The app does not reimplement Gentle Shell. Each agent tab starts `gentle-shell --mode rpc` and talks to it over Pi'

## 星数曲线

```mermaid
xychart-beta
    title "Gentleman-Programming/gentle-shell-gpui 星数(近 15 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 113 --> 853
    line [174, 408, 597, 648, 670, 680, 688, 697, 705, 743, 760, 764, 774, 783, 792]
```

2026-12-07 174 → 2026-12-23 792（+618）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `eb7787b138f0` · [字段定义](../../DATASET.md)*
