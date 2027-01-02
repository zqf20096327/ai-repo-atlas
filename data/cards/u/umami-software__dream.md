# umami-software/dream

⭐ 55 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/umami-software/dream) · [官网](https://dream.umami.is) · 组织维护

**把终端 AI agent 集中到桌面工作区管理**

Dream 是一款桌面应用，将终端中使用的 AI agent CLI（Codex、Claude Code、OpenCode、Grok Build、Google Antigravity）汇集到统一工作区，提供 Chat、Bots、Imagine、Code 四个视图：对话、固定模型与指令的机器人、图像生成与编辑、以及基于 Git worktree 的代码分支审查与 PR 流程。内置本地 Host 进程存储项目与聊天记录并托管 agent 运行，支持跨设备通过 HTTPS 配对同一 Host，也可独立运行 Host 并通过 Hub API 或 MCP 向其他应用开放访问。提供 macOS/Windows/Linux 安装包，开发需 Node.js 24 与 pnpm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 5 种 agent CLI：Codex、Claude Code、OpenCode、Grok Build、Google Antigravity
- Code 视图中 Git worktree 分支对话、审查 diff、提交并开 PR
- 本地 Host 托管项目、聊天与 agent 运行，支持多设备配对与独立部署
- 管理 skills、保存的提示词与 MCP 服务器

## 适用场景

- 在多个 AI agent 之间并行运行任务并集中审查改动
- 将对话沉淀为项目文件夹继续编码
- 跨设备接续同一聊天或跟进运行中的 agent
- 通过 Hub API/MCP 让其他应用访问项目与 agent 运行

## 场景标签

`编码 Agent` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L3: Dream brings the AI agents you use in your
> L18: 1. Install and sign in to at least one agent CLI on your computer. Dream

## 星数曲线

```mermaid
xychart-beta
    title "umami-software/dream 星数(近 3 点)"
    x-axis ["2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 50 --> 56
    line [51, 55, 55]
```

2026-12-30 51 → 2027-01-02 55（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `5d895737e79a` · [字段定义](../../DATASET.md)*
