# liulangjietou/customer_work

⭐ 186 · Java · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/liulangjietou/customer_work) · 个人维护 · 中文 README

**企业客服团队的 Java Agent 客服系统与运营平台**

把客服流程实现为可运行的 Java Agent 系统，覆盖接入鉴权、会话恢复、RAG 与工具调用、退款人工审批、转人工工单、CSAT，以及模型发布、评测门禁、FinOps、SLO 与多租户治理。基于 AgentScope Java、Spring Boot 与 Vue 前端，分为用户侧客服系统与运营控制台两个产品面。可作为客服产品参考实现，也可通过 starter 把 Agent 基础设施嵌入已有 Spring Boot 应用；README 明确说明默认启动不代表完成真实业务集成与生产验收，多项能力默认关闭或需外部条件。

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

- 单一客服 ReActAgent 主链路与独立多 Agent 快慢路由编排
- 模型/Agent/MCP 配置的版本化发布、Eval 门禁、签名与 ACK 机制
- 退款审批挂起、7 态工单状态机与转人工全流程
- 支持百炼、OpenAI、Anthropic、Gemini、Ollama 模型接入

## 适用场景

- 搭建企业智能客服系统并对接订单、售后等业务后端
- 把 Agent 基础设施作为 starter 嵌入已有 Spring Boot 应用
- 对客服 Agent 做评测门禁、灰度发布与成本核算

## 场景标签

`聊天机器人` `RAG` `多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L52: customer-work 把典型客服流程落成一套可运行的 Java Agent 系统：从接入与身份校验、会话恢复、知识与工具调用，
> L57: - **技术基线**：项目版本 `2.4.0`，JDK 17、Spring Boot 3.2.5、AgentScope Java 2.0.5；默认模型为
> L241: |对话与编排|✅|同步 / SSE / WS、结构化意图、AG-UI、单 Agent 主链路、独立多 Agent 快慢路由 / fanout / reduce|H5 不逐消息调用多 Agent|

## 星数曲线

```mermaid
xychart-beta
    title "liulangjietou/customer_work 星数(近 8 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 178 --> 187
    line [179, 180, 181, 183, 184, 185, 186, 186]
```

2026-12-13 179 → 2026-12-23 186（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `09bf45164f2b` · [字段定义](../../DATASET.md)*
