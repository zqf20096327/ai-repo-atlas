# golutra/golutra

⭐ 3,894 · Rust · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/golutra/golutra) · [官网](https://www.golutra.com) · 个人维护 · 中文 README

**多智能体编排桌面平台：统一调度已有 AI CLI 工具并行协作**

Tauri 桌面应用（Vue 3 + Rust），将用户已有的 CLI Agent 工具（golutra-agent、Claude Code、Codex CLI、Gemini CLI、OpenClaw 等 15 种及自定义 CLI）接入同一工作空间，提供多智能体并行执行、任务派发与状态追踪、可视化日志查看、向终端流注入提示词、自定义工作流及模板一键导入导出，面向长期运行的自动化协作场景。通过 golutra-mcp 可接入 MCP 工作流，可调用 EverOS 作为跨会话记忆层。安装方式为 GitHub Releases 下载，支持 Windows/macOS/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 接入 15 种 CLI Agent 工具及自定义启动命令，统一编排调度
- 多智能体并行执行，结果自动回传同一工作流
- 自定义工作流，模板一键导入导出
- 配套 golutra-mcp 与 EverOS 记忆层扩展

## 适用场景

- 把多个 AI CLI 工具放进同一界面并行跑任务、统一看日志
- 为一人公司搭建跨任务的自动化 AI 工作流
- 自动化写小说、发布小红书、视频制作等长流程场景

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L68: golutra is a next-generation multi-agent workspace that transforms your existing CLI tools into a unified AI collab
> L93: - CLI compatibility: golutra-agent, Claude Code, Antigravity CLI, Codex CLI, Grok CLI, PI, DeepSeek Harness, Hermes

## 星数曲线

```mermaid
xychart-beta
    title "golutra/golutra 星数(近 20 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 3881 --> 3895
    line [3882, 3888, 3889, 3890, 3891, 3892, 3890, 3889, 3892, 3891, 3890, 3889, 3888, 3891, 3890, 3892, 3891, 3890, 3891, 3894]
```

2026-11-26 3,882 → 2026-12-25 3,894（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-23 · 置信度 high · 依据 README sha `2486e048de3e` · [字段定义](../../DATASET.md)*
