# Sterll/claude-terminal

⭐ 85 · JavaScript · GPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/Sterll/claude-terminal) · [官网](https://claudeterminal.dev) · 个人维护

**管理 Claude Code 项目的跨平台桌面终端应用**

基于 Electron 与 TypeScript 构建的跨平台桌面应用，用于管理 Claude Code 项目：提供基于 Claude Agent SDK 的聊天界面（流式输出、markdown 渲染、权限卡片、子代理可视化、成本跟踪）、多标签终端环境（xterm.js + WebGL 渲染、分屏）、Git 工作流、文件 diff 查看与多账户绑定。要求 Node.js 18+ 与全局安装的 Claude Code，通过 Releases 安装包或源码构建。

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

- 基于 Claude Agent SDK 的聊天界面，含流式输出与权限管理卡片
- 多标签终端与分屏，GPU 加速渲染（xterm.js + WebGL）
- 每项目绑定独立 Claude 账户与隔离凭据存储
- 会话可镜像到 claude.ai 与移动端远程控制

## 适用场景

- 为多个 Claude Code 项目集中管理终端与会话
- 在桌面端审查、批准或拒绝代理的工具调用与执行计划
- 按项目切换 Claude 账户并跟踪用量与成本

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L34:  A cross-platform desktop application for managing
> L36:  projects with an integrated terminal environment, git workflows, plugin management,
> L98: - Claude Code installed globally

## 星数曲线

```mermaid
xychart-beta
    title "Sterll/claude-terminal 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-26", "2026-11-28", "2026-12-09", "2026-12-17"]
    y-axis "stars" 80 --> 87
    line [81, 82, 84, 85, 86, 85, 85]
```

2026-11-18 81 → 2026-12-17 85（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2ecbb026d58a` · [字段定义](../../DATASET.md)*
