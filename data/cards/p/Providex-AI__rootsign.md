# Providex-AI/rootsign

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Providex-AI/rootsign) · [官网](https://getprovidex.com) · 组织维护

**AI agent 工具调用溯源审计库：防篡改记录并核验操作链**

RootSign 是一个 Python SDK，将 AI agent 的每次工具调用记录为哈希链条目，每条记录携带前一条的 SHA-256 哈希，字段被篡改会破坏链条。在 agent 出错（如错误退款、记录泄露）时，可展示 agent 做了什么、顺序及审批人，rootsign verify 本地判别 VALID/TAMPERED/INCOMPLETE。现有代码外仅需三行调用即可接入，无需数据库、Docker 与 API key。当前为 v0.7.1 alpha，5 个公开调用为稳定接口；云托管 ingest 服务尚未上线，云模式为预览。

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

- SHA-256 哈希链记录工具调用，verify 可检出篡改与删除
- 三行调用接入现有 agent 代码，无需数据库/Docker/API key
- 支持 LangGraph/LangChain、CrewAI、MCP 及任意 Python 函数
- 可导出证据包供审查者查看

## 适用场景

- 为生产环境 agent 的工具调用留存可审计的操作日志
- agent 出错后向审查者证明其操作顺序与审批链
- 满足合规要求下验证记录未被事后篡改

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L17: RootSign is an open-source Python SDK that records each tool call your AI agent makes as a hash-chained record. Whe
> L71: RootSign is at **v0.7.1** and classified as **alpha**. The five calls `init`, `session`, `wrap_tools`, `trace` and 

## 星数曲线

```mermaid
xychart-beta
    title "Providex-AI/rootsign 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-13", "2026-12-19", "2026-12-20", "2026-12-25"]
    y-axis "stars" 12 --> 21
    line [13, 18, 19, 20, 20]
```

2026-11-26 13 → 2026-12-25 20（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `8f5d481f4616` · [字段定义](../../DATASET.md)*
