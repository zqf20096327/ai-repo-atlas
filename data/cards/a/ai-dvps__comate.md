# ai-dvps/comate

⭐ 59 · TypeScript · Apache-2.0 · 推送 2026-11-16 · [GitHub](https://github.com/ai-dvps/comate) · [官网](https://ai-dvps.github.io/comate/) · 组织维护 · 中文 README

**把 Claude Code 等 Agent 装进桌面工作区的任务管理应用**

Comate 是一个通用 Agent 任务桌面工作区（Electron 构建），面向研究、分析、写作、运营、项目管理和开发场景。它将 Agent、项目上下文、本地文件、浏览器操作与权限审批整合在文件夹式 Workspace 中，支持流式会话、多 Agent 活动跟踪、内置 skill-manager 通过对话管理 Skills 与 MCP 服务器，以及定时自动化任务。Agent 后端支持 Claude Code 与 OpenCode，Codex 为实验性开关；运行 Agent 需自备模型凭证，应用本身不含免费推理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Claude Code 与 OpenCode 作为 Agent 后端（Codex 需实验性环境变量开启）
- 文件夹式 Workspace 组织任务，内置 skill-manager 通过对话安装/更新 Skills
- Agent 敏感操作需显式审批，支持 WeCom 与飞书企业集成
- 提供 macOS/Windows/Linux 三平台安装包与 Gitee 国内镜像

## 适用场景

- 在一个桌面应用里管理多个项目的 Agent 任务
- 让 Agent 生成财务分析报告并在关键步骤人工审批
- 通过对话为 Claude Code/Codex/OpenCode 安装和管理 Skills

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L3: Comate is a general-purpose Agent task workspace for research, analysis, writing, operations, project management, an
> L21: - **Bring the right Agent to each task.** Use Claude Code or OpenCode as supported backends. Codex support is exper
> L43: Claude Code and OpenCode are supported Agent backends. Codex is experimental and subject to the production feature 

## 星数曲线

```mermaid
xychart-beta
    title "ai-dvps/comate 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-26"]
    y-axis "stars" 58 --> 70
    line [69, 59, 59]
```

2026-11-27 69 → 2026-12-26 59（-10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ec9f0bcb0b0f` · [字段定义](../../DATASET.md)*
