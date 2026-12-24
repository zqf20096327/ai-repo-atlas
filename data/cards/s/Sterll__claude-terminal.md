# Sterll/claude-terminal

⭐ 87 · JavaScript · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/Sterll/claude-terminal) · [官网](https://claudeterminal.dev) · 个人维护

**给 Claude Code 开发者的桌面终端管理应用**

基于 Electron 的跨平台桌面应用，用于管理 Claude Code 项目：集成终端（多标签、分屏、xterm.js 渲染）、基于 Claude Agent SDK 的聊天界面（流式输出、权限卡片、计划模式、子代理可视化）、git 工作流、插件与多账户管理。支持按项目绑定独立 Claude 账户、会话成本跟踪、文件 diff 审查，并可把会话镜像到 claude.ai 与移动端。前置条件为 Node.js 18+ 与全局安装的 Claude Code。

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

- 集成 Claude Agent SDK 聊天界面：流式响应、权限审批、计划模式、子代理任务追踪
- 多标签终端环境，支持分屏、GPU 加速渲染与多种 shell 选择
- 按项目绑定独立 Claude 账户，凭据隔离并显示用量
- 会话可镜像到 claude.ai/code 与 Claude 移动端，桌面端保留控制权

## 适用场景

- 在桌面端同时管理多个 Claude Code 项目会话
- 审查并审批 agent 对工具调用与文件修改的请求
- 在一台机器上为不同项目使用不同的 Claude 账户
- 从手机查看或驱动桌面上的编码会话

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
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-09", "2026-12-18", "2026-12-24"]
    y-axis "stars" 83 --> 87
    line [84, 85, 86, 85, 86, 86]
```

2026-11-25 84 → 2026-12-24 86（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0f547170587a` · [字段定义](../../DATASET.md)*
