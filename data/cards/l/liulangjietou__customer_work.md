# liulangjietou/customer_work

⭐ 186 · Java · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/liulangjietou/customer_work) · 个人维护 · 中文 README

**基于 AgentScope Java 的企业级智能客服与 Agent 平台**

将典型客服流程实现为可运行的 Java Agent 系统：覆盖接入与身份校验、会话恢复、RAG 与工具调用、退款人工审批、转人工工单、CSAT，以及模型发布、评测门禁、FinOps 与多租户治理。既可作为客服产品参考实现，也可通过 `customer-work-starter` 把 Agent 基础设施嵌入已有 Spring Boot 应用。技术基线为 JDK 17、Spring Boot 3.2.5、AgentScope Java 2.0.5，默认模型为阿里云百炼。README 明确标注各能力成熟度边界，默认启动不等于完成真实业务与生产集成。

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

- 七域业务工具通过 `tool.backend.*` SPI 接入真实系统
- 配置发布含 Eval gate、maker-checker、签名、冻结目标 ACK 与灰度
- 退款申请人工决策闭环与 7 态工单状态机
- 评测集管理、在线实验、SLO 评估与逐调用成本核算

## 适用场景

- 搭建可运行的智能客服系统并对接工单与人工坐席
- 把 Agent 基础设施嵌入已有 Spring Boot 应用
- 需要评测门禁与成本核算的企业 Agent 运营

## 场景标签

`聊天机器人` `RAG` `模型评测` · 领域:对话与助手

## 证据(README 行号)

> L1: # customer-work · 基于 AgentScope Java 的企业级智能客服与 Agent 平台
> L52: customer-work 把典型客服流程落成一套可运行的 Java Agent 系统：从接入与身份校验、会话恢复、知识与工具调用，
> L58:  阿里云百炼，同时已接入 OpenAI、Anthropic、Gemini 与 Ollama 模型扩展。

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `025d765bc156` · [字段定义](../../DATASET.md)*
