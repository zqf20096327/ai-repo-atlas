# Sterll/claude-terminal

⭐ 86 · JavaScript · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/Sterll/claude-terminal) · [官网](https://claudeterminal.dev) · 个人维护 · 中文 README

**管理 Claude Code 项目的跨平台桌面客户端，集成终端与聊天界面**

基于 Electron 的桌面应用，面向使用 Claude Code 的开发者：为项目提供多标签终端、由 Claude Agent SDK 驱动的聊天界面（流式输出、权限审批卡片、Plan 模式、子代理可视化、成本统计）、Git 工作流、插件管理、文件变更 diff 查看与多账号绑定。支持 Windows/macOS/Linux 安装包，也可从源码构建；依赖 Node.js 18+ 和全局安装的 Claude Code，Linux 下 AppImage 需 libfuse2，GitHub token 存储需 libsecret。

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

- 集成 Claude Agent SDK 的聊天界面：流式响应、权限卡片、Plan 模式、子代理可视化
- 每项目多个 Claude Code 终端标签，xterm.js + WebGL 渲染
- 按项目绑定独立 Claude 账号与隔离凭据存储
- 会话可镜像到 claude.ai/code 与 Claude 移动端（只读或可操控）

## 适用场景

- 在一个桌面应用里同时管理多个 Claude Code 项目与会话
- 通过图形界面审批工具调用并查看文件改动 diff
- 在手机上跟进或接管桌面端运行的编码会话
- 为不同项目使用不同的 Claude 账号并分别统计用量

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
    x-axis ["2026-11-22", "2026-11-26", "2026-11-28", "2026-12-09", "2026-12-18", "2026-12-21"]
    y-axis "stars" 83 --> 87
    line [84, 85, 86, 85, 86, 86]
```

2026-11-22 84 → 2026-12-21 86（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b7c61eba1b53` · [字段定义](../../DATASET.md)*
