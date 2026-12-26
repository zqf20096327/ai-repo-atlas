# Babyfat012/multi-channel-data-ai-platform

⭐ 16 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/Babyfat012/multi-channel-data-ai-platform) · [官网](https://babyfat012.github.io/multi-channel-data-ai-platform/) · 个人维护

**电商卖家的多云渠道数据湖仓+退货预测+AI 问答平台**

面向在 Amazon、TikTok Shop、Shopify、Walmart、Shopee 等五个渠道开店的卖家，把各渠道订单汇入 Bronze/Silver/Gold 湖仓，训练 LightGBM 模型预测订单行 30 天内退货/退款风险，并提供由 Data Agent 与 Model Agent 组成的 AI 问答，从同一份数据回答卖家问题。数据为合成数据，模拟真实市场导出中的重复、偏斜、schema 变更与迟到事件。数据平台跑在 EC2 Docker Compose，ML/LLM 部分跑在 EKS；本地可用 Docker Compose 启动 MinIO/PostgreSQL 合成源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五渠道订单汇入 Iceberg 湖仓，Debezium CDC 延迟 0.3–0.7 秒
- Feast 特征库 + KServe 模型服务 + Evidently 漂移监控触发重训
- Coordinator 将问题分发给 Data/Model Agent，经 MCP 与网关访问 API
- agentgateway 提供 key 校验、限流、脱敏与 A/B 分流，Langfuse 版本化提示词

## 适用场景

- 让我把多渠道电商订单统一进一个湖仓做分析
- 训练并部署订单退货风险预测模型
- 通过 AI 问答直接查询销售与退货风险数据
- 搭建带评测与网关的 agent 生产化流水线

## 场景标签

`MLOps` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L4: Walmart, Shopee). It brings every Channel's orders into one Bronze / Silver / Gold lakehouse, predicts whether an Or
> L5: Line will be Returned or Refunded within 30 days of delivery, and gives the Seller an AI chat whose agents answer fr
> L67: - **Agents:** a Coordinator splits each question between a Data Agent and a Model Agent (kagent, A2A). Their tools 

## 星数曲线

```mermaid
xychart-beta
    title "Babyfat012/multi-channel-data-ai-platform 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-25", "2026-12-26"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-10 15 → 2026-12-26 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `21bbd7dc97a1` · [字段定义](../../DATASET.md)*
