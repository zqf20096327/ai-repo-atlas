# Sterll/claude-terminal

⭐ 86 · JavaScript · GPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/Sterll/claude-terminal) · [官网](https://claudeterminal.dev) · 个人维护

**管理 Claude Code 项目的跨平台桌面终端应用**

基于 Electron 与 TypeScript 的桌面应用，为使用 Claude Code 的开发者提供集成环境：每个项目可开多个 Claude Code 终端标签页，内置由 Claude Agent SDK 驱动的聊天界面（流式输出、Markdown 渲染、权限卡片、计划模式、子代理可视化、成本与 token 统计），并覆盖 git 工作流、插件管理、文件 diff 审阅、多账号凭据隔离，以及将会话镜像到 claude.ai 与移动端的远程控制。前置要求 Node.js 18+ 与全局安装的 Claude Code。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Claude Agent SDK 聊天界面：流式响应、权限卡片、计划模式、子代理任务追踪
- 多 Claude Code 终端标签页，xterm.js + WebGL 渲染，最多四分屏
- 每个项目绑定独立 Claude 账号，凭据隔离存储
- 会话可镜像到 claude.ai 与 Claude 移动端，支持只读或完全驱动

## 适用场景

- 在一个桌面界面里同时管理多个项目的 Claude Code 会话
- 通过聊天 UI 审批代理的工具调用与执行计划
- 按项目切换 Claude 账号并跟踪各会话的 token 与费用
- 在手机上接续或操控桌面上的 Claude 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L34:  A cross-platform desktop application for managing
> L126: ### Chat UI (Claude Agent SDK)
> L98: - Claude Code installed globally

## 星数曲线

```mermaid
xychart-beta
    title "Sterll/claude-terminal 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-20", "2026-11-26", "2026-11-28", "2026-12-05"]
    y-axis "stars" 77 --> 87
    line [81, 78, 81, 82, 84, 85, 86, 86]
```

2026-11-02 81 → 2026-12-05 86（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `cf179c22cd3d` · [字段定义](../../DATASET.md)*
