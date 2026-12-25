# B4Dr-L/distributed-inventory-insights

⭐ 3 · Python · 推送 2026-12-13 · [GitHub](https://github.com/B4Dr-L/distributed-inventory-insights) · 个人维护

**零售库存与客户数据的 AI 运营助手，支持人工审批与本地降级**

面向 NovaTech Hardware 零售店管理者的分布式库存与客户洞察助手：由两个 Spring Boot gRPC 微服务（库存、客户订单）+ FastAPI 网关 + React 前端组成，各自隔离 PostgreSQL 数据库。AI 侧提供多轮工具调用、TF-IDF 政策 RAG（POL-01..POL-06）、SSE 实时调用追踪；写操作以提案卡形式经人工审批后才改库。具备两层容错：微服务层熔断器（CLOSED/OPEN/HALF_OPEN）与云 LLM 断网时切换本地 Ollama（qwen2.5:3b）。通过 Docker Compose 一键部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨两个隔离数据库的 AI 工具调用与 TF-IDF 政策 RAG
- Human-in-the-Loop：写操作需人工审批才落库
- 熔断器 + 云 LLM 到本地 Ollama 的粘性故障切换
- SSE 实时流式展示 gRPC/RAG/LLM 调用轨迹

## 适用场景

- 店长用自然语言同时查询低库存与畅销商品并获取补货政策建议
- 补货、新建商品等写操作经审批卡确认后执行
- 演示断网或微服务宕机时的部分响应与本地模型降级
- 运行自带 pytest 与基准测试评估熔断器恢复行为

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L21: Instead of querying separate dashboards or writing manual SQL joins across isolated databases, store managers inter
> L73: - **Multi-Round AI Agent & Lexical Policy RAG:** Dynamic tool-calling across inventory, customer orders, top-sellin
> L77:  - _LLM inference layer:_ Zero-quota TCP cloud reachability check (`No Internet · Ollama Fallback`) and sticky per-

## 星数曲线

```mermaid
xychart-beta
    title "B4Dr-L/distributed-inventory-insights 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `d079aec1adfc` · [字段定义](../../DATASET.md)*
