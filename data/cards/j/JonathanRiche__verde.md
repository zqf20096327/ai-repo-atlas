# JonathanRiche/verde

⭐ 39 · Zig · MIT · 推送 2026-12-07 · [GitHub](https://github.com/JonathanRiche/verde) · [官网](https://verdeai.dev) · 个人维护

**编码 agent 的原生平铺桌面工作区：多 agent 并排协作**

用 Zig 构建的原生桌面应用，把 Codex、Claude Code、Cursor、OpenCode 等多个编码 agent 以 GUI 聊天或内嵌 TUI 的形式并排运行在同一窗口中，可平铺聊天、终端与内置浏览器。通过本地 CLI 或 ACP 协议驱动机器上已有的 agent，不托管模型、不代理提示、无遥测。提供会话守护进程使任务在关闭窗口后继续运行，配套 iOS/Android/Web 客户端可在手机上审批和转向。MIT 许可，提供 Linux/macOS/Windows 安装包。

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

- 支持 11 种 agent（GUI 聊天或 TUI）并可通过 ACP 接入任意自定义 agent
- 内置浏览器 Design Mode：点击元素即把视觉上下文发给 agent
- Headless 会话守护进程：关闭窗口后 agent 任务继续运行
- 移动端/Web 客户端支持远程审批、转向和 diff 审阅

## 适用场景

- 在同一个仓库里让多个 agent 各自并行处理不同任务
- 手机上远程审批 agent 的命令请求并中途调整任务
- 在一个平铺工作区里同时使用聊天、终端和浏览器预览开发服务器

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L49: - **Every agent, side by side.** Codex, Claude Code, OpenCode, Cursor, Pi, FX, Grok Build, Antigravity and Muse Cod
> L50: - **Uses the plans you already have.** Verde drives the provider CLIs on your machine. It does not host models or p
> L87: |Agent|GUI chat|Terminal TUI|How Verde talks to it|

## 星数曲线

```mermaid
xychart-beta
    title "JonathanRiche/verde 星数(近 7 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-15", "2026-11-20", "2026-11-26", "2026-12-05", "2026-12-09"]
    y-axis "stars" 31 --> 40
    line [32, 34, 35, 36, 37, 39, 39]
```

2026-11-10 32 → 2026-12-09 39（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `f523a0f7e77b` · [字段定义](../../DATASET.md)*
