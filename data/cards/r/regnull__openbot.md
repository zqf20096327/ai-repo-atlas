# regnull/openbot

⭐ 57 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/regnull/openbot) · 个人维护

**自托管多 AI bot 协作平台：工具+记忆+互相交接**

OpenBot 是一个开源、自托管的平台，用于运行一组持久化 AI bot：每个 bot 有名称、描述与行为指令，在共享线程中与人及其他 bot 对话，使用可插拔工具与长期记忆（LangMem），并可经 HTTP webhook/REST API 被外部系统访问。核心是统一的 actor 模型——bot、人、外部系统均有持久收件箱，bot 收到消息后运行 LLM 驱动的 agent 循环。内置 shell/文件/HTTP 工具、Python 插件工具与 MCP 服务器工具，敏感操作可要求人工审批。前端为 React，桌面端为 Electron，默认 SQLite、可切 Postgres。注：`run_shell` 未沙箱化。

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

- 统一的 actor 模型：bot、人、外部系统均以收件箱+线程方式通信
- 工具支持内置 shell/文件/HTTP、自写 Python 插件与任意 MCP 服务器（含 OAuth）
- 每 bot 长期记忆（LangMem）与自动后台反思，敏感操作可暂停等待人工审批
- 提供 macOS/Linux 桌面安装包及 Electron 桌面端，LLM 提供商可插拔

## 适用场景

- 搭建多 bot 流水线：主官 bot 派活给工程师 bot，再由评审、QA bot 接力
- 把外部系统以 webhook actor 身份接入同一对话线程
- 给 bot 配置长期记忆让其在多次任务中积累上下文
- 本地运行需要人工审批环节的自动化工作流

## 场景标签

`多智能体` `聊天机器人` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L18: OpenBot is an open-source, self-hosted platform for running a team of persistent AI bots. Each
> L21: external systems over HTTP. Chains of bots form workflows: for example, a Chief of Staff bot
> L27: when mail arrives, runs an LLM-driven agent loop with tools and memory, and replies, which in turn

## 星数曲线

```mermaid
xychart-beta
    title "regnull/openbot 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 47 --> 58
    line [48, 49, 50, 49, 50, 52, 53, 54, 55, 57]
```

2026-12-03 48 → 2027-01-01 57（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `88043e69ad26` · [字段定义](../../DATASET.md)*
