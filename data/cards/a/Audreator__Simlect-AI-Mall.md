# Audreator/Simlect-AI-Mall

⭐ 71 · Java · MIT · 推送 2026-12-01 · [GitHub](https://github.com/Audreator/Simlect-AI-Mall) · [官网](https://www.simlect.com) · 个人维护 · 中文 README

**为开发者提供融入对话导购与智能客服的电商微服务系统**

B2C 单商家电商平台的完整实现：Java 侧按商品、订单、支付、营销、库存等拆分为 Spring Cloud 微服务，Python 独立进程的智能客服 Agent 经 MCP Server 调用 15 个业务工具（9 读 / 6 写提案）。读操作直接返回结构化数据，写操作走「提案、用户确认、Java 执行」闭环，模型不直改业务库。搜索采用 ES 关键词 + 向量 RRF 与相关性过滤，交易含防超卖、幂等与订单状态机。提供 www.simlect.com 在线体验，本地部署需 JDK 17、Docker、Node.js、Python 3.11+ 及 LLM/Embedding API Key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LangGraph 编排 LLM + 15 个 MCP 业务工具，多子问题拆解并行执行
- 写操作经提案-确认-Lua CAS 原子落定，模型不直改业务库
- ES 关键词 + 向量 RRF 混合搜索，含相关性过滤与热销兜底
- MySQL 行锁防超卖、RabbitMQ 延迟关单、订单状态机集中约束

## 适用场景

- 搭建带 AI 客服对话导购的 B2C 电商系统
- 参考微服务拆分与分库设计的电商后端实现
- 学习 LLM 写操作经用户确认闭环的 Agent 落地方式

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: B2C 单商家电商在线平台。面向“只能手动搜商品”的传统体验，把**对话导购、混合搜索与可执行智能客服**融入电商全流程：浏览、咨询、下单、售后均可在对话里完成读操作，写操作经“提案、用户确认、Java 执行”闭环，模型不直改业务库
> L7: Java 侧按领域拆成商品、订单、支付、营销（优惠券）、库存等微服务，基于 Spring Cloud 协作；智能客服为 **Python Agent 独立进程**，经 Gateway 统一对外。
> L17: |**AI + 传统电商**|LangGraph 编排 LLM + 15 个业务工具（9 读 / 6 写提案）；**自主规划**优先，少强制调工具；多子问题拆解后逐条回复；流式 WebSocket（复用站内通知）；商品/订单卡片由

## 星数曲线

```mermaid
xychart-beta
    title "Audreator/Simlect-AI-Mall 星数(近 10 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-20", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 60 --> 72
    line [61, 62, 64, 65, 66, 67, 68, 70, 71, 71]
```

2026-11-13 61 → 2026-12-12 71（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `fea2adfa1fe4` · [字段定义](../../DATASET.md)*
