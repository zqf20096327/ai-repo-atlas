# off-grid-ai/OGAC

⭐ 34 · TypeScript · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/off-grid-ai/OGAC) · [官网](https://console.getoffgridai.co) · 组织维护

**自托管企业 AI 治理控制台：模型网关+合规管道+自然语言构建应用**

Off Grid AI 的控制台组件（OGAC），面向企业运行私有、受治理的 AI：管理员一次性定义策略、护栏、审计与知识库，全员在其上构建应用与 agent。核心机制包括统一模型网关（默认 OGAD 本地网关，OpenAI 兼容）、三层检查（确定性阻断、ML 护栏、LLM-as-judge）、带签名与引用的审计记录，以及通过环境变量替换后端引擎（LanceDB/Qdrant、Ragas、Langfuse、OpenSearch 等）。安装需 Docker 与 Node 22+，采用 Source-Available 许可证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一治理网关：路由、护栏、观察与阻断每一次模型调用
- 三层检查机制：确定性规则、ML 护栏、LLM-as-judge 评分
- 治理规则一次定义，全员与 agent 自动继承
- 后端引擎可换：默认一方实现，环境变量指向开源引擎

## 适用场景

- 企业内非技术人员用自然语言构建 KYC、理赔分诊等受治理工作流
- 在自有服务器上运行带审计与合规导出（ISO 42001/NIST AI RMF/EU AI Act）的 AI 平台
- 为每次模型调用统一设置预算、成本追踪与 PII 防护

## 场景标签

`模型网关` `工作流自动化` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L22: Every piece you need to run AI in a company already exists. A gateway to the models. Evals. Guardrails.
> L90: One governed door to every model: route, guardrail, observe, and kill every call from one place
> L117: - **Gateway.** One governed door to every model. Local by default. Cloud routing is opt-in and masks

## 星数曲线

```mermaid
xychart-beta
    title "off-grid-ai/OGAC 星数(近 12 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-06", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 22 --> 35
    line [23, 24, 25, 26, 27, 28, 30, 31, 34, 33, 34, 34]
```

2026-11-20 23 → 2026-12-19 34（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4dd3b6b4ef61` · [字段定义](../../DATASET.md)*
