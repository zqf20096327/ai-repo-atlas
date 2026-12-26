# chenweidaben/JLAIharnessos

⭐ 11 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/chenweidaben/JLAIharnessos) · 组织维护 · 中文 README

**面向三级公立医院的 AI 原生医院操作系统底座**

由杭州健澜科技维护的医院信息化底座，将 BFF、门诊/住院/药房等领域服务、自研智能体编排器（YAML/JSON DSL、12 类节点、DAG 校验、人工挂起恢复）、FHIR R4 网关与数据底座置于同一 Bun 运行时与 PostgreSQL 16 schema 内。AI 编排层对接 Anthropic SDK、MCP SDK 与 OpenAI 兼容端点（默认 DeepSeek），内置 36 个 MCP 医疗工具与四类个人智能体。含安全合规章（JWT/RBAC+ABAC、审计哈希链、PII 脱敏、Prompt Injection 防护）与 Prometheus/Jaeger 可观测体系。支持 DEMO_MODE 内存数据离线启动，完整运行依赖 PG/Redis/Kafka/ES 等基础设施。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研 Orchestrator：声明式 DSL、DAG 校验、状态机、断点重试、人工挂起恢复
- FHIR R4 原生网关，暴露 Patient/Encounter 等资源的 search/read/validate/history 操作
- 36 个医疗工具经 MCP 协议注册暴露，四类 MUSE 个人智能体
- 内置安全合规机制：JWT、RBAC+ABAC、审计哈希链、PII 脱敏、Prompt Injection 防护

## 适用场景

- 三级公立医院构建 AI 原生院级信息化底座
- 医院系统按电子病历六级、互联互通四甲等评级做合规改造
- 对接院内 HIS/EMR/LIS/PACS 系统并叠加智能体编排能力
- 开发者以 DEMO_MODE 离线体验后接入真实数据库开发

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: **健澜AI原生医院操作系统OS（`jlmedaios`）** 是一套面向三级公立医院的 AI 原生医院底座。它不是"传统 HIS + AI 外挂"，而是把 **BFF、领域服务、AI 编排、数据底座、FHIR 网关、CDS** 
> L20: - **AI 编排层**：自研 Orchestrator，提供声明式 YAML/JSON DSL（12 类节点）、安全表达式沙箱、DAG 校验、状态机、断点重试、人工挂起恢复，对接 `@anthropic-ai/sdk@0.80.
> L52: |AI 编排|同进程|`src/orchestrator/`、`src/bff/llm/`、`src/bff/agents/`|声明式 DSL、MCP tool、Agent run|

## 星数曲线

```mermaid
xychart-beta
    title "chenweidaben/JLAIharnessos 星数(近 4 点)"
    x-axis ["2026-10-18", "2026-12-19", "2026-12-22", "2026-12-26"]
    y-axis "stars" 7 --> 12
    line [8, 10, 11, 11]
```

2026-10-18 8 → 2026-12-26 11（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8d5ab6378256` · [字段定义](../../DATASET.md)*
