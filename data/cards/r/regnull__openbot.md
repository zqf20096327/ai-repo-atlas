# regnull/openbot

⭐ 57 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/regnull/openbot) · 个人维护

**自托管多 AI bot 协作平台：持久 bot 组队干活**

自托管平台，用于运行一组持久化 AI bot。每个 bot 有名称、描述与行为指令，通过统一 actor 模型通信：bot、人类与外部系统都是带持久 inbox 的 actor，bot 被消息唤醒后运行带工具与记忆的 LLM agent 循环。支持多 bot 工作流（@mention 交接、防循环跳数限制）、插件式工具（内置 shell/文件/HTTP、Python 插件、MCP 服务器）、LangMem 长期记忆、人工审批暂停机制、REST/webhook 外部接入、React 前端（SSE 实时更新）与 SQLite/Postgres 存储。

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

- 统一 actor 模型：bot、人类、webhook 外部系统共用同一消息机制
- 工具可插拔：内置 shell/file/HTTP、自定义 Python 插件、任意 MCP 服务器（含 OAuth）
- per-bot 长期记忆（LangMem）与每次运行后的后台反思
- 敏感操作前人工审批（ask_human），run 暂停等待回答

## 适用场景

- 搭建多 bot 工作流，如 engineer 开 PR、reviewer 审查、qa 测试合并
- 让外部系统通过 webhook/REST 与 bot 团队交换消息
- 在需要人工把关的场景中让 bot 请求批准后再执行敏感操作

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `045eecb42e74` · [字段定义](../../DATASET.md)*
