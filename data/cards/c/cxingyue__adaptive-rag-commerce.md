# cxingyue/adaptive-rag-commerce

⭐ 3 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/cxingyue/adaptive-rag-commerce) · 个人维护 · 中文 README

**按问题复杂度路由检索策略的多智能体 RAG 电商客服系统**

本机可运行的多智能体 RAG 电商客服：回答退货政策、查询订单物流，用户授权后发起退款/取消，证据不足或越界时拒答。核心机制是把「是否检索、检索几跳、是否调工具」收敛为可枚举、可单测的 RoutingStrategy，由 LangGraph 条件边在 DIRECT/SINGLE/MULTI/AGENT/REFUSE 五条策略间分流；写操作默认返回 pending_action 等人工确认（HITL），带忠实度检查、提示注入检测与三级上下文压缩。默认 SQLite + 内存向量库，无需 Docker；API key 留空时自动切换 FakeLLMProvider 跑通链路。README 声明这是工程能力展示，非已上线生产系统。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按问题复杂度在五条检索/动作策略间路由，路由逻辑可脱离 LLM 单独单元测试
- BM25 与向量并行召回、RRF 融合加 Cross-Encoder 精排的混合检索
- HITL 人工确认：高风险写操作先返回 pending_action，确认后才执行，带幂等键防重复扣减
- Web 界面同时展示回答引用、逐步执行轨迹与文档原文，指标按策略分桶

## 适用场景

- 本机演示一套带引用、轨迹与拒答护栏的电商客服问答
- 学习如何把检索路由做成可测试的枚举决策而非散落 if
- 体验退款/取消类写操作的人工确认流程
- 运行离线评测脚本复现意图识别与检索指标

## 场景标签

`RAG` `多智能体` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L1: Adaptive-RAG 多智能体电商客服 —— 按问题复杂度在 DIRECT / SINGLE / MULTI / AGENT / REFUSE 之间路由
> L28: 这是一个可以本机跑起来的多智能体 RAG 电商客服系统。它回答退货政策、查询订单与物流、在用户授权后发起退款或取消，并且在证据不足或请求越界时明确拒答。整个项目围绕一个判断展开：**不同的问题不该走同一条链路**。问候语不需要检索
> L92: 默认使用 **SQLite + 内存向量库**，不强制 Docker，目标是 5 分钟内让 `POST /api/v1/chat` 跑通。

## 星数曲线

```mermaid
xychart-beta
    title "cxingyue/adaptive-rag-commerce 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `51df98273705` · [字段定义](../../DATASET.md)*
