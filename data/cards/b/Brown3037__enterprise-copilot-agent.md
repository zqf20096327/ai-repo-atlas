# Brown3037/enterprise-copilot-agent

⭐ 3 · Java · 推送 2026-12-08 · [GitHub](https://github.com/Brown3037/enterprise-copilot-agent) · 个人维护 · 中文 README

**面向企业客服的 Java+Python 多智能体对话后端**

提供浏览器工作台的企业客服后端：Java 21/Spring Boot 3.4 经 Spring AI 接入 DeepSeek，提供 SSE 流式对话与 Planner/Executor/Critic 多智能体编排，含单轮反思与结构化计划校验；Python/FastAPI 用 LangGraph 条件边分流咨询、自动建单与人工核对，经 Bearer 鉴权回调 Java 查单与事务建单。机制包括 RAG 售后政策检索（向量+关键词联合排序）、MySQL 事务与 Outbox 通知、Redis 会话记忆与 Lua 限流、提示词护栏、Prometheus 指标与 k6 压测记录。支持 Docker Compose 一键启动，无模型密钥时部分功能可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Planner/Executor/Critic 多智能体编排，单轮 Self-Reflection 与结构化计划校验
- RAG 售后政策检索：Markdown 分片向量与关键词联合排序，可配 OpenAI 兼容 Embedding 接口
- LangGraph 条件边分流建单/人工核对/咨询，服务间 Bearer 鉴权与幂等键防重
- Redis Lua 限流、提示词护栏、MySQL Outbox 通知与 Micrometer/Prometheus 可观测性

## 适用场景

- 搭建可查询订单、核对售后政策并登记工单的企业客服工作台
- 需要多智能体编排与人工审核兜底的售后自动化流程
- 参考 Java 与 Python 跨语言服务联调及幂等建单的实现
- 带固定响应压测与热点订单并发基准的客服系统性能验证

## 场景标签

`聊天机器人` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3: Enterprise Copilot Agent 是一套提供浏览器工作台的企业客服系统。用户可以查询订单、核对售后政策、登记待审核工单，或生成人工交接草稿。工作台支持 SSE 流式对话、Java 多智能体和 Python LangG
> L5: Java 端基于 Java 21、Spring Boot 3.4 和 Spring AI 接入 DeepSeek，由 Planner、Executor 和 Critic 完成任务规划、工具调用和结果复核。Python 端使用 Fas

## 星数曲线

```mermaid
xychart-beta
    title "Brown3037/enterprise-copilot-agent 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `809265e2fd42` · [字段定义](../../DATASET.md)*
