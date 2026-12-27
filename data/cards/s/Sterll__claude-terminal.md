# Sterll/claude-terminal

⭐ 87 · JavaScript · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/Sterll/claude-terminal) · [官网](https://claudeterminal.dev) · 个人维护

**管理 Claude Code 项目的跨平台桌面终端应用**

基于 Electron 与 TypeScript 构建的桌面应用，为 Claude Code 开发者提供项目管理环境：集成聊天界面（基于 Claude Agent SDK，含流式输出、markdown/mermaid/KaTeX 渲染、权限卡片、计划模式、子代理可视化）、多标签终端（xterm.js + WebGL 渲染）、git 工作流、插件管理、文件 diff 查看、多账户绑定与用量/成本跟踪，并支持将会话镜像到 claude.ai 与移动端。前置要求 Node.js 18+ 与全局安装的 Claude Code；提供安装包下载与源码构建两种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Claude Agent SDK 的聊天界面，含权限卡片、计划模式与子代理可视化
- 多标签终端与最多四窗格分割视图，GPU 加速渲染
- 每个项目可绑定独立 Claude 账户，凭据隔离存储
- 会话可镜像到 claude.ai 与 Claude 移动端，支持只读或完全驱动

## 适用场景

- 在桌面端集中管理多个 Claude Code 项目与会话
- 通过聊天 UI 审批代理的工具调用与执行计划
- 跟踪各会话的模型用量与美元成本
- 在手机上跟进或继续桌面上的编码会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L34:  A cross-platform desktop application for managing
> L36:  projects with an integrated terminal environment, git workflows, plugin management,
> L126: ### Chat UI (Claude Agent SDK)

## 星数曲线

```mermaid
xychart-beta
    title "Sterll/claude-terminal 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-09", "2026-12-18", "2026-12-25", "2026-12-27"]
    y-axis "stars" 84 --> 88
    line [86, 85, 86, 87, 87]
```

2026-11-28 86 → 2026-12-27 87（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e550fbea32b2` · [字段定义](../../DATASET.md)*
