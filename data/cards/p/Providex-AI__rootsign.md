# Providex-AI/rootsign

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Providex-AI/rootsign) · [官网](https://getprovidex.com) · 组织维护

**为 AI agent 工具调用记录防篡改溯源日志的 Python SDK**

RootSign 是 Python SDK，将 agent 的每次工具调用记录为哈希链条目，每条携带前一条的 SHA-256 哈希，编辑哈希字段即断链。在现有代码周围加三个调用即可接入，agent 逻辑不变；`rootsign verify --local` 校验链条，编辑报 TAMPERED、删除报 INCOMPLETE，并可导出证据包供审查。无需数据库、Docker 或 API key，需 Python 3.11+。当前版本 v0.7.0 标注为 alpha，云模式为预览（托管 ingest 服务未上线）。提供 LangGraph/LangChain、CrewAI、MCP 集成示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- SHA-256 哈希链记录工具调用，verify 可判定 VALID/TAMPERED/INCOMPLETE
- 三个调用（init/wrap_tools/trace 等）接入现有 agent 代码，逻辑不变
- 提供 LangGraph、CrewAI、MCP 集成与可运行示例
- 支持导出 evidence bundle、PII 脱敏、人工审批等指南场景

## 适用场景

- 退款等高风险操作出错时还原 agent 的操作顺序与审批来源
- 审计 agent 会话记录是否被事后篡改
- 面向 EU AI Act 等合规要求留存决策溯源证据

## 场景标签

 · 领域:AI agent 可观测性与审计/合规

## 证据(README 行号)

> L17: RootSign is an open-source Python SDK that records each tool call your AI agent makes as a hash-chained record. Whe
> L62: |Integrations|LangGraph and LangChain · CrewAI · MCP · Any Python function|
> L71: RootSign is at **v0.7.0** and classified as **alpha**. The five calls `init`, `session`, `wrap_tools`, `trace` and 

## 星数曲线

```mermaid
xychart-beta
    title "Providex-AI/rootsign 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-13", "2026-12-19", "2026-12-20", "2026-12-24"]
    y-axis "stars" 12 --> 21
    line [13, 18, 19, 20, 20]
```

2026-11-25 13 → 2026-12-24 20（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ee5491797b48` · [字段定义](../../DATASET.md)*
