# Sterll/claude-terminal

⭐ 86 · JavaScript · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/Sterll/claude-terminal) · [官网](https://claudeterminal.dev) · 个人维护

**给 Claude Code 用户提供桌面端项目管理与终端/聊天集成环境**

基于 Electron 的跨平台桌面应用（Windows/macOS/Linux），用于管理 Claude Code 项目：集成终端（xterm.js + WebGL 渲染、分屏、多标签）、基于 Claude Agent SDK 的聊天界面（流式输出、权限卡片、计划模式、子代理可视化、成本追踪）、git 工作流与 Linear 工单集成、插件管理、多账户绑定及 claude.ai/移动端远程控制。前置要求 Node.js 18+ 与全局安装的 Claude Code；Releases 提供安装包，也可从源码构建。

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

- 基于 Claude Agent SDK 的聊天界面，支持流式输出、权限审批与计划模式
- 每项目多个 Claude Code 终端标签，GPU 加速渲染与最多四分屏
- 每项目绑定独立 Claude 账户，凭据隔离并显示用量
- 支持会话接入 claude.ai 与 Claude 移动端，可只读镜像或远程驱动

## 适用场景

- 在桌面端统一管理多个 Claude Code 项目与会话
- 通过聊天界面审批工具调用并追踪 token 成本
- 用手机远程查看或继续桌面上的编码会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L34:  A cross-platform desktop application for managing
> L36:  projects with an integrated terminal environment, git workflows, plugin management,
> L126: ### Chat UI (Claude Agent SDK)

## 星数曲线

```mermaid
xychart-beta
    title "Sterll/claude-terminal 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-28", "2026-12-09", "2026-12-18", "2026-12-22"]
    y-axis "stars" 83 --> 87
    line [84, 85, 86, 85, 86, 86]
```

2026-11-23 84 → 2026-12-22 86（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e90e05492da6` · [字段定义](../../DATASET.md)*
