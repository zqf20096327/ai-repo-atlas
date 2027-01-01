# opensquad-ai/opensquad

⭐ 11 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/opensquad-ai/opensquad) · [官网](https://github.com/opensquad-ai/opensquad) · 组织维护 · 中文 README

**本地优先的多智能体协作框架，PM/Coder/QA 群聊协作完成任务**

OpenSquad 以本地优先方式运行多智能体协作：每个 agent 作为独立进程运行，拥有各自的 LLM 连接、工具集与记忆，通过群聊以 @提及、休眠/唤醒机制通信，由 PM agent 协调任务分解、Coder 实现、QA 独立验证。提供 Collab Card 工作流模板、20 个内置插件、Markdown 技能文件、MCP 服务器接入与跨会话语义记忆。通过 Web UI、Telegram、飞书/QQ 等渠道交互，数据与 API key 保留在本机。安装方式覆盖一键脚本、uv、pip、npm 引导包与 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 独立进程架构，可分别重启与配置
- 群聊协作机制：@提及、可中断休眠、状态查询
- 20 个内置插件与 MCP 服务器动态接入
- 本地优先：数据与 API key 不上传第三方

## 适用场景

- 让 PM/Coder/QA 多角色 agent 协作完成软件开发任务
- 通过 Collab Card 模板执行代码评审、研究类工作流
- 在飞书/QQ/Telegram 上接入自己的 agent 团队

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L18: OpenSquad is a local-first multi-agent collaboration framework. Multiple autonomous agents (PM, Coder, QA, etc.) co
> L26: OpenSquad enables multiple AI agents to collaborate like a real team. Each agent runs as an independent process wit
> L59: - **MCP support** — Dynamically connect external MCP servers to extend tool capabilities

## 星数曲线

```mermaid
xychart-beta
    title "opensquad-ai/opensquad 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-30 11 → 2027-01-01 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `63bbfde90a30` · [字段定义](../../DATASET.md)*
