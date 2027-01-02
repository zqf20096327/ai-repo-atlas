# regnull/openbot

⭐ 57 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/regnull/openbot) · 个人维护

**自托管平台：运行一支会用工具、有记忆、可互相交接的 AI bot 团队**

OpenBot 以 actor 模型统一人、bot 与外部系统：每个 actor 持有持久收件箱，通过共享线程投递消息；bot 被唤醒后运行 LLM 驱动的 agent 循环，可调用内置 shell/file/HTTP 工具、自定义 Python 插件工具与 MCP 服务器工具，并通过 @mention 在 bot 间交接（带跳数上限防循环）。提供 per-bot 长期记忆（LangMem）、敏感操作前人工审批、签名 webhook/REST 接入外部系统、SSE 实时 React 界面。默认 SQLite，改 URL 即可换 Postgres。架构基于 FastAPI/LangGraph，桌面端为 Electron 壳。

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

- actor 模型：bot、人与 webhook 外部系统同以收件箱消息交互
- 工具可插拔：内置 shell/file/HTTP、Python 插件目录、任意 MCP 服务器（含 OAuth）
- per-bot 长期记忆（LangMem）与运行后自动后台反思
- 敏感动作前 ask_human/审批标志，run 暂停等待人工答复

## 适用场景

- 搭建 chief_of_staff→engineer→reviewer→qa 式的多 bot 协作工作流
- 把内部系统以 actor 身份接入，通过 webhook 与 bot 团队交换消息
- 需要 bot 记住长期上下文并在执行敏感操作前请人审批的场景

## 场景标签

`Agent 框架` `多智能体` `Agent 记忆` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L19: OpenBot is an open-source, self-hosted platform for running a team of persistent AI bots. Each
> L28: when mail arrives, runs an LLM-driven agent loop with tools and memory, and replies, which in turn
> L49: - **Tools**: built-in shell/file/HTTP tools rooted at a workspace directory, a plugin

## 星数曲线

```mermaid
xychart-beta
    title "regnull/openbot 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-13", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 48 --> 58
    line [49, 50, 49, 50, 52, 53, 54, 55, 57, 57]
```

2026-12-04 49 → 2027-01-02 57（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `aa0a5d36cb12` · [字段定义](../../DATASET.md)*
