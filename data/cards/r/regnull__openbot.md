# regnull/openbot

⭐ 52 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/regnull/openbot) · 个人维护

**自托管的多 AI bot 团队协作平台：bot 用工具、带记忆、互相交接任务**

OpenBot 是一个自托管平台，用于运行一组持久化 AI bot。核心是统一的 actor 模型：bot、人类和外部系统都是带持久收件箱的 actor，通过共享线程互发消息；bot 收到消息后运行带工具与记忆的 LLM agent 循环并回复。bot 通过 @mention 交接形成工作流（如 Chief of Staff 委派 Engineer，Reviewer 审查，QA 请求人工批准），带跳数上限防止循环。内置 shell/file/HTTP 工具、Python 插件与任意 MCP 服务器工具，LangMem 长期记忆，敏感操作可要求人工批准，支持 SQLite/Postgres。提供 Electron 桌面应用（macOS/Linux，无 Windows 构建）与源码运行方式，run_shell 未沙箱化。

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

- actor 模型：bot/人类/外部系统统一为带收件箱的参与者
- 工具可插拔：内置 shell/file/HTTP、Python 插件、任意 MCP 服务器（remote/stdio + OAuth）
- bot 间 @mention 交接与跳数限制，敏感操作前 ask_human 批准
- 支持 OpenRouter/OpenAI/Anthropic/xAI 或本地 Ollama，密钥加密存储

## 适用场景

- 搭建多 bot 协作流水线（工程实现→审查→QA→合并）
- 通过 webhook 把外部系统接入 bot 线程协同工作
- 本地自托管跑一支带长期记忆的 AI 助手团队
- 给每个 bot 配置不同工具集并控制人工审批环节

## 场景标签

`多智能体` `Agent 框架` `Agent 记忆` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An open-source, self-hosted platform for running a team of persistent AI bots.
> L27: when mail arrives, runs an LLM-driven agent loop with tools and memory, and replies, which in turn
> L48: - **Tools**: built-in shell/file/HTTP tools rooted at a workspace directory, a plugin

## 星数曲线

```mermaid
xychart-beta
    title "regnull/openbot 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-29", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 45 --> 53
    line [46, 47, 48, 49, 50, 49, 50, 52, 52]
```

2026-11-24 46 → 2026-12-23 52（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `87787495cdcf` · [字段定义](../../DATASET.md)*
