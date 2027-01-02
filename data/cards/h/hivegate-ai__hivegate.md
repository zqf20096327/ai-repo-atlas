# hivegate-ai/hivegate

⭐ 10 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/hivegate-ai/hivegate) · [官网](https://hivegate.dev/?utm_source=github-repo) · 组织维护

**把 Agno agent 以生产 REST API 交付的运行时服务**

基于 FastAPI 与 Agno 3 构建的开源 agent 运行时：每个终端用户连接一次 Google/Microsoft OAuth，agent 即可在该用户的邮件、日历、联系人、文件与任务中代为操作，发送邮件等风险动作会暂停等待人工批准。agent、prompt 与 skill 以数据形式经 REST API 管理而无需重新部署；支持多 agent 团队、Docker/Kubernetes 容器 worker、MCP 服务器注册、按 token 与美元计量的用量统计及可插拔追踪。提供 uv/pipx 安装与一键云部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每用户 OAuth 令牌存储与自动刷新，以用户身份操作 Google/Microsoft 服务
- 人工审批流：发送邮件等动作需经 API 批准或拒绝后才执行
- agent/prompt/skill 以数据管理，REST API 创建与版本化，无需重新部署
- token 与 USD 成本逐次记录，Claude 模型启用 prompt caching

## 适用场景

- 让 agent 代表用户在其 Gmail/日历/网盘中执行操作并留审批闸口
- 以 SaaS 形式向多租户交付 agent 服务并计量成本
- 注册 MCP 服务器并按 agent 挂载复用
- 用 Supervisor 团队与容器 worker 跑多 agent 工作流

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: HiveGate is an open-source FastAPI service built on Agno 3. Each user connects Google or Microsoft once. Your agent
> L14: > Not a request-routing API gateway like Kong. HiveGate runs AI agents and exposes them over a REST API. It was cal
> L58: Agno gives you the agent itself: model calls, tools, memory and teams. Its own AgentOS can also serve agents over H

## 星数曲线

```mermaid
xychart-beta
    title "hivegate-ai/hivegate 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `215224cb2a9b` · [字段定义](../../DATASET.md)*
