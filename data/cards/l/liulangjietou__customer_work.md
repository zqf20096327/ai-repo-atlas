# liulangjietou/customer_work

⭐ 181 · Java · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/liulangjietou/customer_work) · 个人维护 · 中文 README

**面向企业的 Java 智能客服与 Agent 运营平台**

基于 AgentScope Java 2.0.5 的 Java Agent 系统，把客服全流程落成可运行实现：接入校验、会话记忆、RAG、七域业务工具、退款人工审批、转人工工单、CSAT，以及模型发布门禁、评测（EvalOps）、FinOps、SLO 与多租户治理。提供两套产品面：用户侧 H5/HTTP/SSE/WebSocket 客服与运营控制台。既可作完整参考实现，也可仅引入 starter 把 Agent 基础设施嵌入已有 Spring Boot 应用。默认模型为阿里云百炼，需 API Key；部分能力默认关闭或依赖 MySQL/Redis/Nacos 等外部条件。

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

- 基于 AgentScope Java 的单一客服 ReActAgent 主链路与独立多 Agent 编排
- 退款人工审批闭环与 7 态工单状态机（AI 自助↔人工坐席）
- 配置发布带不可变版本、Eval gate、maker-checker、签名与冻结目标 ACK
- 支持百炼、OpenAI、Anthropic、Gemini、Ollama 多模型路由与配额治理

## 适用场景

- 搭建需要退款审批、转人工与工单闭环的智能客服系统
- 把 Agent 基础设施（会话、记忆、RAG、工具 SPI）嵌入已有 Spring Boot 应用
- 对模型/Agent 资产做发布门禁、评测与成本核算的运营治理
- 构建带租户隔离与配额的多租户客服 SaaS

## 场景标签

`模型网关` `模型评测` `RAG` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L47: customer-work 把典型客服流程落成一套可运行的 Java Agent 系统：从接入与身份校验、会话恢复、知识与工具调用，
> L237: |模型与路由|🟡|百炼、OpenAI、Anthropic、Gemini、Ollama；重试、兜底、模型资产、连续失败/恢复阈值、冷却、人工 override、动态健康路由 overlay、不可变路由、主体 / 租户配额|没有“成
> L253: - JDK 17；Maven 3.9 推荐。

## 星数曲线

```mermaid
xychart-beta
    title "liulangjietou/customer_work 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 178 --> 182
    line [179, 180, 181, 181]
```

2026-12-13 179 → 2026-12-16 181（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `9b894b979062` · [字段定义](../../DATASET.md)*
