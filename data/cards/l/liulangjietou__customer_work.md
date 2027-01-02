# liulangjietou/customer_work

⭐ 189 · Java · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/liulangjietou/customer_work) · 个人维护 · 中文 README

**给客服团队的可运行 Java 智能客服与 Agent 平台参考实现**

把典型客服流程落成一套可运行的 Java Agent 系统：覆盖接入与身份校验、会话恢复、RAG 知识与工具调用、退款人工审批、转人工工单、CSAT，以及模型发布门禁、评测（EvalOps）、FinOps、SLO 与多租户治理。既可作为可运行的客服产品参考实现，也可仅引入 customer-work-starter 把 Agent 基础设施嵌入已有 Spring Boot 应用。默认模型为阿里云百炼，并接入 OpenAI、Anthropic、Gemini 与 Ollama 扩展；docker-compose 仅编排 app-server 与部分基础设施。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一客服 ReActAgent 主链路 + 独立多 Agent 快慢路由/fanout/reduce
- 退款人工审批闭环与 7 态工单状态机（AI 自助↔人工坐席）
- 配置不可变版本发布：Eval gate、maker-checker、签名与冻结目标 ACK
- 运营控制面管理模型、Agent、MCP、评测、账单与 AI 编码助手

## 适用场景

- 作为企业智能客服系统的 Java 参考实现进行二次开发
- 把 customer-work-starter 嵌入已有 Spring Boot 应用复用 Agent 基础设施
- 需要人工审批、转人工工单与多租户治理的客服场景
- 对模型发布做评测门禁与灰度下发

## 场景标签

`聊天机器人` `RAG` `多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L52: customer-work 把典型客服流程落成一套可运行的 Java Agent 系统：从接入与身份校验、会话恢复、知识与工具调用，
> L57: - **技术基线**：项目版本 `2.4.0`，JDK 17、Spring Boot 3.2.5、AgentScope Java 2.0.5；默认模型为
> L96: |`customer-work-starter`|—|可复用 Agent 基础设施：模型、会话、记忆、RAG、工具 SPI、治理中间件、审批与工单|AgentScope Java、Spring Boot AutoConfigura

## 星数曲线

```mermaid
xychart-beta
    title "liulangjietou/customer_work 星数(近 10 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2027-01-01", "2027-01-02"]
    y-axis "stars" 178 --> 190
    line [179, 180, 181, 183, 184, 185, 186, 188, 189, 189]
```

2026-12-13 179 → 2027-01-02 189（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5f1bfb9d072c` · [字段定义](../../DATASET.md)*
