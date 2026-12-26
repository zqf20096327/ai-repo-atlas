# liulangjietou/customer_work

⭐ 188 · Java · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/liulangjietou/customer_work) · 个人维护 · 中文 README

**基于 AgentScope Java 的企业级智能客服与 Agent 平台**

将典型客服流程落成一套可运行的 Java Agent 系统：覆盖接入与身份校验、会话恢复、知识与工具调用、退款人工审批、转人工工单与 CSAT，以及模型发布门禁、评测、FinOps、SLO 与多租户治理。既可作为客服产品参考实现，也可通过 customer-work-starter 将 Agent 基础设施嵌入已有 Spring Boot 应用。技术基线为 JDK 17、Spring Boot 3.2.5、AgentScope Java 2.0.5；默认模型为阿里云百炼，README 明确说明默认启动不代表已完成生产集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 用户侧客服系统（H5/HTTP/SSE/WebSocket/工单）与运营控制台两套产品面
- 模型、Agent、MCP、渠道、评测、发布、账单等运营控制能力
- 7 态工单状态机、退款人工审批闭环与转人工机制
- 租户行级隔离、配置不可变版本发布、ACK 冻结集合等治理机制

## 适用场景

- 搭建企业智能客服系统并对接真实订单、售后、会员业务系统
- 在已有 Spring Boot 应用中嵌入 Agent 基础设施（starter）
- 对客服 Agent 做评测门禁、灰度发布与成本核算
- 构建支持多租户与人工审批的客服 SaaS

## 场景标签

`模型评测` `RAG` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L52: customer-work 把典型客服流程落成一套可运行的 Java Agent 系统：从接入与身份校验、会话恢复、知识与工具调用，
> L57: - **技术基线**：项目版本 `2.4.0`，JDK 17、Spring Boot 3.2.5、AgentScope Java 2.0.5；默认模型为
> L244: |模型与路由|🟡|百炼、OpenAI、Anthropic、Gemini、Ollama；重试、兜底、模型资产、连续失败/恢复阈值、冷却、人工 override、动态健康路由 overlay、不可变路由、主体 / 租户配额|没有“成

## 星数曲线

```mermaid
xychart-beta
    title "liulangjietou/customer_work 星数(近 9 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 178 --> 189
    line [179, 180, 181, 183, 184, 185, 186, 188, 188]
```

2026-12-13 179 → 2026-12-26 188（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d0de6b8a0851` · [字段定义](../../DATASET.md)*
