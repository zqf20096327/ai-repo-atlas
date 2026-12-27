# regnull/openbot

⭐ 53 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/regnull/openbot) · 个人维护

**自托管多 AI bot 团队协作平台，工具+长期记忆**

自托管平台，用于运行一组持久化 AI bot：每个 bot 有名称、描述与行为指令，在共享线程中与人及其他 bot 对话，通过 @mention 交接形成工作流（含跳数上限防循环）。统一 actor 模型：bot、人、外部系统都是有持久收件箱的 actor，bot 被唤醒后运行 LLM agent 循环。工具可插拔（shell/文件/HTTP、自定义 Python 插件、MCP server），支持 per-bot 长期记忆（LangMem）、敏感操作人工审批、REST API 外部接入。技术栈为 Python/FastAPI 后端 + React/Electron 前端，默认 SQLite 可切 Postgres。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 actor 模型：bot、人、webhook 外部系统在同一收件箱体系中通信
- 可插拔工具：内置 shell/文件/HTTP 工具、自定义 Python 插件、任意 MCP server（含 OAuth）
- per-bot 长期记忆（LangMem），每次运行后自动后台反思
- 敏感操作人工审批机制（ask_human / per-tool 审批标志）

## 适用场景

- 搭建多 bot 协作工作流，如工程师-审查-QA 流水线处理 PR
- 把 webhook 驱动的外部系统接入 bot 对话线程
- 需要长期记忆和人工审批的自动化任务助理

## 场景标签

`多智能体` `Agent 框架` `Agent 记忆` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L18: OpenBot is an open-source, self-hosted platform for running a team of persistent AI bots. Each
> L40: - **Actor model runtime**: bots, humans, and external systems are all actors with inboxes; one
> L48: - **Tools**: built-in shell/file/HTTP tools rooted at a workspace directory, a plugin

## 星数曲线

```mermaid
xychart-beta
    title "regnull/openbot 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-27"]
    y-axis "stars" 46 --> 54
    line [47, 48, 49, 50, 49, 50, 52, 53, 53]
```

2026-11-28 47 → 2026-12-27 53（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `2aff7e83885f` · [字段定义](../../DATASET.md)*
