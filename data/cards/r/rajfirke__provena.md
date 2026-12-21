# rajfirke/provena

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/rajfirke/provena) · [官网](https://rajfirke.github.io/provena) · 个人维护

**为 AI Agent 上下文管线提供防篡改审计与来源校验的 Python 库**

嵌入 Agent 上下文管线的治理层：每次检索调用记录 SHA-256 内容哈希、来源校验、新鲜度检查，并以哈希链构成可检测篡改的审计轨迹，支持 HMAC 签名。提供 LOG/WARN/BLOCK 三级策略引擎，被拦截记录仍持久化；支持多 Agent 交接追踪与 TrailAggregator 聚合。附 CLI（verify/audit/report 可生成 PDF 合规报告），映射 EU AI Act Art. 9/10/12/13/14/26 与 OWASP ASI06。核心零依赖，可选 PostgreSQL 后端；SQLite 后端限单进程单写入者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SHA-256 哈希链审计轨迹，可验证完整性并检测篡改
- 来源校验、新鲜度检查与三级策略执行（LOG/WARN/BLOCK）
- 6 个框架适配器：LangChain、LlamaIndex、CrewAI、AutoGen、OpenAI Agents SDK、Google ADK
- EU AI Act 条款映射与 PDF 合规报告生成

## 适用场景

- 为高风险 AI 系统准备 EU AI Act 要求的日志与数据血缘
- RAG 管线中记录并校验每个检索来源的完整性与时效性
- 多 Agent 流水线做交接追踪与统一治理审计
- 阻断被策略判定不合格的上下文输入并留存拒绝原因

## 场景标签

`RAG` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L11: **Context governance for agentic AI systems.**
> L17: Provena adds tamper-evident audit trails to any AI agent's context pipeline — in one decorator:
> L210: The LLM path belongs to your application. Provena observes and logs

## 星数曲线

```mermaid
xychart-beta
    title "rajfirke/provena 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-10", "2026-12-21"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-22 19 → 2026-12-21 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f5c81bf618a3` · [字段定义](../../DATASET.md)*
