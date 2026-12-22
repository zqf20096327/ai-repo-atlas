# the-onewho-knocks/HexaFinance

⭐ 18 · TypeScript · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/the-onewho-knocks/HexaFinance) · 个人维护

**面向开发者的模拟投资平台，附多代理 LLM 股票研究服务**

以 Go（Clean/Hexagonal 架构、Chi 路由）实现的投资组合模拟后端：支持用户注册与 JWT/Google OAuth 认证、虚拟资金买卖交易、支出记录、实时行情（RapidAPI）、SSE 价格流、技术指标与净值时间序列。另含独立 Python（FastAPI + LangGraph）服务，运行 7 节点多代理股票研究流水线（新闻/财务/行情/SEC/RAG/记忆/聚合），支持 Gemini 与 Groq，无 LLM key 时回退为确定性规则逻辑。README 自述为架构演示型项目，交易使用虚拟余额，不涉及真实资金。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 7 节点 LangGraph 多代理研究流水线（新闻→财务→行情→SEC→RAG→记忆→聚合）
- Provider-agnostic LLM 网关（Gemini/Groq），无 key 时切换确定性规则回退
- SEC 文件 RAG：分块嵌入、Qdrant 语义检索、重排序与相关性阈值过滤
- Go 侧提供 goroutine 并发扇出取价、SSE 实时价格流与 Redis 缓存策略

## 适用场景

- 用虚拟资金模拟股票买卖并跟踪净值变化
- 对某只股票生成含风险点与置信度的研究报告
- 学习 Go 六边形架构与多代理 LLM 服务的组合实践

## 场景标签

`多智能体` `RAG` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L3: A production-grade financial simulation platform: a **Go** backend built on Clean/Hexagonal Architecture, paired wit
> L16: 10) A 7-node LangGraph multi-agent pipeline (news → financials → market → SEC filings → vector retrieval → memory →
> L111: ### AI Stock Research Engine

## 星数曲线

```mermaid
xychart-beta
    title "the-onewho-knocks/HexaFinance 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-23 18 → 2026-12-22 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `9aed82827233` · [字段定义](../../DATASET.md)*
