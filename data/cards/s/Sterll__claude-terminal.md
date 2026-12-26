# Sterll/claude-terminal

⭐ 87 · JavaScript · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/Sterll/claude-terminal) · [官网](https://claudeterminal.dev) · 个人维护

**给 Claude Code 开发者的跨平台桌面客户端：集成终端与会话管理**

基于 Electron 与 TypeScript 构建的桌面应用，用于管理 Claude Code 项目：提供由 Claude Agent SDK 驱动的聊天界面（流式响应、markdown/mermaid/KaTeX 渲染、权限卡片、计划模式、子代理可视化）、多标签终端、Git 工作流、插件管理、工单集成（Linear）与多账户隔离。支持 Windows/macOS/Linux 安装包，也可从源码构建；前置条件为 Node.js 18+ 与全局安装的 Claude Code。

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

- Claude Agent SDK 驱动的聊天界面：流式响应、权限卡片、计划模式、子代理任务跟踪
- 每个项目可绑定独立 Claude 账户，凭据相互隔离
- 多标签终端：xterm.js + WebGL 渲染、分屏、捕获终端输出
- Token 用量与美元成本状态栏跟踪，支持 1M 上下文（API 模式）

## 适用场景

- 在图形界面中同时管理多个 Claude Code 项目与会话
- 按项目隔离 Claude 账户与凭据
- 查看会话改动的文件 diff 并与 PR/工单联动
- 从手机端通过 claude.ai 远程查看或驱动桌面会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L34:  A cross-platform desktop application for managing
> L126: ### Chat UI (Claude Agent SDK)
> L167: - Multiple Claude Code terminals per project with tabbed interface

## 星数曲线

```mermaid
xychart-beta
    title "Sterll/claude-terminal 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-09", "2026-12-18", "2026-12-25", "2026-12-26"]
    y-axis "stars" 84 --> 88
    line [85, 86, 85, 86, 87, 87]
```

2026-11-27 85 → 2026-12-26 87（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `baf52e034b9f` · [字段定义](../../DATASET.md)*
