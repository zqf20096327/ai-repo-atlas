# JonathanRiche/verde

⭐ 41 · Zig · MIT · 推送 2027-01-01 · [GitHub](https://github.com/JonathanRiche/verde) · [官网](https://verdeai.dev) · 个人维护

**为 AI 编码代理提供原生平铺桌面工作区，多代理并排运行**

用 Zig 自研 GPU UI 框架构建的原生桌面工作区，把多个编码代理（Codex、Claude Code、Cursor、OpenCode 等）以 GUI 聊天窗格或终端 TUI 的形式并排平铺运行，可搭配内置浏览器（含 Design Mode 可视化取上下文）与 Ghostty 终端。代理的 CLI 与订阅计划运行在用户本机，Verde 不托管模型、不代理提示词。核心机制包括会话守护进程（关窗后台继续运行）、Changes 面板按聊天追踪文件变更、手机端审批与中途转向、`verde live` IPC 脚本化控制。使用前提是本机已安装并登录至少一个代理 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多代理并排平铺：GUI 聊天、TUI、终端与内置浏览器共存一窗
- 会话守护进程托管回合，关闭窗口后代理继续运行
- Design Mode：点击网页元素将视觉上下文发给代理
- Changes 面板按聊天归因文件变更，支持提交/PR/回退

## 适用场景

- 在同一工作区同时跑多个编码代理处理不同任务
- 离开工位时用手机审批代理操作并转向对话
- 在浏览器里框选元素让代理直接改界面代码
- 从命令行脚本化检查与操控正在运行的代理

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L49: - **Every agent, side by side.** Codex, Claude Code, OpenCode, Cursor, Pi, FX, Grok Build, Antigravity and Muse Cod
> L50: - **Uses the plans you already have.** Verde drives the provider CLIs on your machine. It does not host models or p
> L87: |Agent|GUI chat|Terminal TUI|How Verde talks to it|

## 星数曲线

```mermaid
xychart-beta
    title "JonathanRiche/verde 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-27", "2026-12-28", "2027-01-02"]
    y-axis "stars" 36 --> 42
    line [37, 39, 40, 41, 41]
```

2026-12-04 37 → 2027-01-02 41（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `c6bb381cd9ee` · [字段定义](../../DATASET.md)*
