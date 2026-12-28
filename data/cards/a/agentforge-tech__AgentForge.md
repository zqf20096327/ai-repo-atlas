# agentforge-tech/AgentForge

⭐ 12 · Java · MIT · 推送 2026-12-27 · [GitHub](https://github.com/agentforge-tech/AgentForge) · [官网](https://agentforge-tech.github.io/AgentForge/) · 组织维护 · 中文 README

**Java 开发者的 AI Agent 框架与工作台：从模型层向上构建生产级 Agent**

面向 Java 开发者的开源 Agent 框架，采用自底向上设计：先建立统一模型抽象（ChatModel/StreamingChatModel，提供 OpenAI 与 Anthropic 实现），再逐层构建 Tool、ChatMemory、Middleware、ReAct 推理循环与 Agent 运行时。附带的 agentforge-service 是单用户 Agent 工作台，覆盖模型配置、Agent 构建/调试/版本/发布、会话历史与回放，默认 SQLite 可切 MySQL，提供 Docker 一键安装脚本。HITL 审批、Harness 本地运行时为初始版本，远程沙箱等仍在路线图中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 统一模型协议层：provider 中立的 ChatModel 抽象，含 OpenAI 兼容与 Anthropic 实现
- ReAct 运行时：同步/流式统一 API、窗口 ChatMemory、可插拔中间件链、步骤限制与取消重试
- 工具生态：本地 @Tool 方法、HTTP 插件与 MCP 服务器统一为函数调用标准
- HITL 权限审批与 ask_user 中断，Agent Loop Trace 火焰图/流程图与 SSE 会话回放

## 适用场景

- 在 Java/Spring Boot 应用中嵌入 ReAct Agent 与工具调用能力
- 本地启动工作台进行 Agent 的配置、调试、版本管理与发布
- 接入 MCP 服务器与 HTTP 插件构建统一工具生态
- 需要审批中断与执行轨迹回放的人机协同 Agent 场景

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: AgentForge is an open-source Agent framework for Java developers, built **from the lowest-level LLM capabilities up
> L29: - **ReAct agent runtime** — one API for both sync and streaming, window ChatMemory, a pluggable Middleware chain (l

## 星数曲线

```mermaid
xychart-beta
    title "agentforge-tech/AgentForge 星数(近 5 点)"
    x-axis ["2026-10-26", "2026-12-06", "2026-12-07", "2026-12-26", "2026-12-28"]
    y-axis "stars" 2 --> 13
    line [3, 10, 11, 12, 12]
```

2026-10-26 3 → 2026-12-28 12（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `3bf03aba3779` · [字段定义](../../DATASET.md)*
