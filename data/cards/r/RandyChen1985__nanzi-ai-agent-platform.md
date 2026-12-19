# RandyChen1985/nanzi-ai-agent-platform

⭐ 289 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/RandyChen1985/nanzi-ai-agent-platform) · 个人维护 · 中文 README

**面向企业的多智能体编排与 ChatBI 数据洞察平台**

基于 AgentScope 与 FastAPI 的企业级智能体编排与执行平台，覆盖对话编排、RAG 知识检索、ChatBI 数据查询、安全沙箱执行、MCP 双向集成与 Token 审计治理。内置智能委派（sub_agent_call）、五策略沙箱、长期记忆与 RBAC 权限控制，支持 Docker 镜像构建与离线部署，也提供 dev.sh 本地开发脚本。部署依赖 MySQL/PostgreSQL 与 Redis 等外部组件。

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

- 多智能体委派编排：Main 主助手串行/并行委派专家智能体
- ChatBI Text-to-SQL 闭环：SQL 报错自愈与 sql_plan 计划推演
- 五策略安全沙箱（Local/Docker/K8s/E2B/SSH）执行代码
- MCP 双向集成：出站透传用户身份，入站作为 MCP 服务端

## 适用场景

- 企业搭建内部多智能体助手并接入自有知识库
- 业务人员用自然语言直查数据库生成报表
- 通过嵌入 SDK 把智能体对话窗口集成到现有业务系统

## 场景标签

`Agent 框架` `多智能体` `数据分析` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L10: > **企业级 AI 智能体编排与执行平台**
> L13: Python AgentScope FastAPI SQLAlchemy MySQL PostgreSQL Apache Doris ClickHouse Redis
> L29: > 一句话概括：把 **对话编排 → 数据与知识检索 → 安全执行 → 开放集成 → 治理审计** 串成一条链路，细节见下方 核心能力。

## 星数曲线

```mermaid
xychart-beta
    title "RandyChen1985/nanzi-ai-agent-platform 星数(近 20 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 239 --> 293
    line [243, 245, 246, 247, 248, 253, 255, 256, 258, 263, 265, 266, 271, 273, 275, 276, 281, 283, 286, 289]
```

2026-11-20 243 → 2026-12-19 289（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `fb87e50152f4` · [字段定义](../../DATASET.md)*
