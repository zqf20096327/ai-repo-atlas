# Sterll/claude-terminal

⭐ 86 · JavaScript · GPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/Sterll/claude-terminal) · [官网](https://claudeterminal.dev) · 个人维护

**管理 Claude Code 项目的跨平台桌面终端应用**

基于 Electron 的跨平台桌面应用，面向使用 Claude Code 的开发者，提供集成终端、聊天界面（基于 Claude Agent SDK，流式输出、权限卡片、计划模式、子代理可视化）、多标签终端与分屏、git 工作流（PR 列表、CI 状态）、会话成本追踪、多账户绑定与 claude.ai/手机端远程接管等。安装途径包括下载 Releases 安装包或源码构建；前置要求 Node.js 18+ 与全局安装的 Claude Code；Linux 下 AppImage 需 libfuse2，GitHub token 存储需 libsecret。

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

- 基于 Claude Agent SDK 的聊天界面：权限卡片、计划模式、子代理可视化、文件回滚
- 多标签 Claude Code 终端，xterm.js + WebGL 渲染，最多四窗格分屏
- 按项目绑定独立 Claude 账户与凭据隔离，成本与用量追踪
- 会话可共享到 claude.ai/code 与 Claude 手机端，支持只读镜像或完全接管

## 适用场景

- 在同一桌面应用中管理多个 Claude Code 项目与会话
- 通过图形界面审批 Agent 工具调用与执行计划
- 在手机上跟进或驱动桌面上的 Claude 会话
- 按项目切换 Claude 账户并查看各账户用量

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L34:  A cross-platform desktop application for managing
> L98: - Claude Code installed globally
> L126: ### Chat UI (Claude Agent SDK)

## 星数曲线

```mermaid
xychart-beta
    title "Sterll/claude-terminal 星数(近 8 点)"
    x-axis ["2026-10-28", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-20", "2026-11-26", "2026-11-28", "2026-11-30"]
    y-axis "stars" 77 --> 87
    line [81, 78, 81, 82, 84, 85, 86, 86]
```

2026-10-28 81 → 2026-11-30 86（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `5d896497654c` · [字段定义](../../DATASET.md)*
