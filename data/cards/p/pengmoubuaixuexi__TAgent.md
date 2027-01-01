# pengmoubuaixuexi/TAgent

⭐ 181 · Java · MIT · 推送 2026-12-12 · [GitHub](https://github.com/pengmoubuaixuexi/TAgent) · [官网](https://tagentapp.cn/) · 个人维护 · 中文 README

**面向开发者的 Java/Spring AI Agent 工程化框架与实践项目**

基于 Java 17、Spring Boot 3.4.3、Spring AI 与 DDD 分层构建的 AI Agent 工程项目，覆盖 Agent 请求从接入、统一路由、运行时装配到规划执行、RAG、四层记忆、MCP 工具治理、人工审批、执行中干预与 SSE 流式输出的完整链路。提供 Fixed/Auto/Flow 三种执行模式、动态 MCP 工具补挂、运行快照与步骤级重做、Prometheus/ELK/Jaeger 观测，并提供在线工作台供注册用户体验和自建 Agent。限制：平台试用额度有限，产物格式暂不支持 Word/PDF/Excel。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Fixed/Auto/Flow 三种 Agent 执行模式与数据库驱动装配
- 动态 MCP 工具补挂：路由预推断与 request_tool 元工具结合 PgVector 语义匹配
- Agentic RAG 四种查询策略与四层记忆体系
- 运行编号快照支持步骤级定点重做与断线续作

## 适用场景

- 学习 Java/Spring AI Agent 工程化落地实践
- 搭建带知识库、MCP 工具与审批流程的个人 Agent
- 研究 MCP 工具治理、Agentic RAG 与多层记忆机制

## 场景标签

`Agent 框架` `RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: 🚀 **面向生产实践的 AI Agent 工程框架**
> L14: > 不只是简单的模型封装，而是覆盖 Agent 请求的完整生命周期：接入、路由、运行时装配、规划执行、RAG、记忆、MCP 工具治理、人工审批、交互通知、执行中干预，到 SSE 流式输出和全链路观测。
> L18: TAgent 是一个基于 **Java 17**、**Spring Boot**、**Spring AI** 和 **DDD 分层架构** 构建的企业级 AI Agent 工程实践项目。

## 星数曲线

```mermaid
xychart-beta
    title "pengmoubuaixuexi/TAgent 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-30", "2027-01-01"]
    y-axis "stars" 179 --> 206
    line [204, 203, 199, 198, 199, 200, 199, 181]
```

2026-12-03 204 → 2027-01-01 181（-23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c428592fd6d9` · [字段定义](../../DATASET.md)*
