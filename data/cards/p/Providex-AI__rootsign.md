# Providex-AI/rootsign

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/Providex-AI/rootsign) · [官网](https://getprovidex.com) · 组织维护

**给 AI agent 记录防篡改操作溯源日志的 Python SDK**

RootSign 是一个 Python SDK，把 agent 的每次工具调用记录为哈希链条目：每条记录携带前一条的 SHA-256 哈希，篡改任一哈希字段会断链，rootsign verify 可报告 VALID/TAMPERED/INCOMPLETE 三种状态及退出码。围绕现有代码只需加三个调用，不改 agent 逻辑；无数据库、无 Docker、无 API key 即可运行，支持导出供审查的证据包，并可切换 PostgreSQL 运行。当前版本 v0.7.2，分类为 alpha，仅 init/session/wrap_tools/trace/verify 五个调用为稳定接口，托管云服务尚未上线。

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

- 工具调用记录为 SHA-256 哈希链，verify 检测篡改与删除
- 三个调用接入现有 agent 代码，不改 agent 逻辑
- 支持导出证据包与 PII 脱敏、人工审批记录
- 集成 LangGraph/LangChain、CrewAI 与 MCP，示例应用随仓库提供

## 适用场景

- agent 出现错误退款或泄露后追溯其操作顺序与审批人
- 合规审查时向审计方出示防篡改的操作证据
- 按 EU AI Act 等要求留存 agent 决策与行动日志

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L17: RootSign is an open-source Python SDK that records each tool call your AI agent makes as a hash-chained record. Whe
> L71: RootSign is at **v0.7.2** and classified as **alpha**. The five calls `init`, `session`, `wrap_tools`, `trace` and 

## 星数曲线

```mermaid
xychart-beta
    title "Providex-AI/rootsign 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-19", "2026-12-20", "2027-01-02"]
    y-axis "stars" 12 --> 21
    line [13, 18, 19, 20, 20]
```

2026-12-04 13 → 2027-01-02 20（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `40b29f148637` · [字段定义](../../DATASET.md)*
