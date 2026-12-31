# Sterll/claude-terminal

⭐ 87 · JavaScript · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/Sterll/claude-terminal) · [官网](https://claudeterminal.dev) · 个人维护

**管理 Claude Code 项目的跨平台桌面客户端（Electron）**

基于 Electron 与 TypeScript 的桌面应用，为使用 Claude Code 的开发者提供项目管理与终端环境：每个项目可开多个 Claude Code 终端标签页（xterm.js + WebGL 渲染、分屏）、集成基于 Claude Agent SDK 的聊天界面（流式响应、权限卡片、Plan 模式、子代理可视化、成本统计），并含 git 工作流、插件管理、文件 diff 查看、多账户绑定与 claude.ai/移动端远程会话。支持 Windows/macOS/Linux 安装包，也可源码构建。需 Node.js 18+ 且全局安装 Claude Code。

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

- 多标签 Claude Code 终端，GPU 加速渲染，最多四路分屏
- 基于 Claude Agent SDK 的聊天界面：权限审批、Plan 模式、子代理跟踪、成本/Token 统计
- 每项目绑定独立 Claude 账户与隔离凭据存储
- 会话可镜像到 claude.ai 与 Claude 移动端，支持手机查看或接管

## 适用场景

- 在一个桌面应用里集中管理多个 Claude Code 项目会话
- 审批、追踪和回滚 Claude 对代码库的修改
- 在手机上继续跟进桌面端进行中的编码会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L34:  A cross-platform desktop application for managing
> L126: ### Chat UI (Claude Agent SDK)
> L167: - Multiple Claude Code terminals per project with tabbed interface

## 星数曲线

```mermaid
xychart-beta
    title "Sterll/claude-terminal 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-18", "2026-12-25", "2026-12-31"]
    y-axis "stars" 84 --> 88
    line [86, 85, 86, 87, 87]
```

2026-12-02 86 → 2026-12-31 87（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f50d1b7811e4` · [字段定义](../../DATASET.md)*
