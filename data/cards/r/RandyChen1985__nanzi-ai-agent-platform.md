# RandyChen1985/nanzi-ai-agent-platform

⭐ 295 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/RandyChen1985/nanzi-ai-agent-platform) · 个人维护 · 中文 README

**面向企业的多智能体编排与 ChatBI 数据分析平台**

基于 AgentScope 与 FastAPI 的企业级智能体平台，覆盖对话编排、Text-to-SQL 查数、RAG 知识库、五策略安全沙箱执行与 Token 审计治理。支持多 Agent 委派协作、Redis 长期记忆、MCP 双向集成与嵌入式 Chat SDK，提供用户/角色/菜单级 RBAC 与 LDAP/SSO 登录。README 未提供模型本地推理能力，模型调用依赖外部 API 端点配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Agent 智能委派与专家直选（sub_agent_call 串行/并行）
- ChatBI Text-to-SQL 闭环：SQL 护栏、报错自愈与 sql_plan 计划推演
- 五策略安全沙箱（Local/Docker/K8s/E2B/SSH）与浏览器自动化接管
- 企微/钉钉/飞书/邮件/Webhook 多通道定时任务与全链路 Trace

## 适用场景

- 企业自然语言直查业务数据库并生成订阅报表
- 搭建多专家协同的内部智能助手并嵌入业务系统
- 统一管理知识库检索、长期记忆与权限审计

## 场景标签

`Agent 框架` `多智能体` `数据分析` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L10: > **企业级 AI 智能体编排与执行平台**
> L74: * **智能委派**：未指定智能体时进入 `Main` 自主判断，需要时经 `sub_agent_call` / `sub_agent_batch_call` 委派授权专家，不设外层语义路由 LLM。
> L27: **NanZi 智能体平台** 是专为企业级复杂场景打造的 AI 智能中枢。

## 星数曲线

```mermaid
xychart-beta
    title "RandyChen1985/nanzi-ai-agent-platform 星数(近 18 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28"]
    y-axis "stars" 253 --> 298
    line [256, 258, 263, 265, 266, 271, 273, 275, 276, 281, 283, 286, 289, 290, 291, 293, 294, 295]
```

2026-11-29 256 → 2026-12-28 295（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `550834d498d7` · [字段定义](../../DATASET.md)*
