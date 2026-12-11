# fortalbrz/llmopenfinance

⭐ 3 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/fortalbrz/llmopenfinance) · 个人维护

**面向个人用户的银行数据 LLM 财务问答助手**

终端/网页聊天应用：通过 Pluggy（巴西 Open Finance）与 Teller（美国）同步用户自己的账户、信用卡、投资与贷款数据到本地 DuckDB，LLM 通过调用确定性 SQL 工具回答消费、账单、贷款余额等问题。LLM 层基于 pyllmrouter，支持 Claude、Codex、Gemini 及本地 Ollama/llama.cpp，可按 --provider 显式选择或自动探测；提供 /sync、/summary 等命令、pt-BR/英文双语、带 token 保护的本地 web 服务。美国侧接入标记为 TODO，未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持多 provider：Claude/Codex/Gemini（含 OAuth 登录）与本地 Ollama/llama.cpp
- 回答数字来自本地确定性 SQL 工具调用，附带本地交易分类与流水 enrichment
- 本地 DuckDB 增量同步账户、流水、账单、投资与贷款
- web 服务仅监听 loopback，带一次性 token 与 DNS-rebinding 防护

## 适用场景

- 在终端用自然语言查询自己各银行的支出与订阅
- 本地运行模型分析财务数据以满足隐私要求
- 用 /summary 让模型基于财务快照给出理财建议
- 通过网页聊天页多人标签页共享同一会话查询账目

## 场景标签

`数据分析` `聊天机器人` · 领域:效率与自动化

## 证据(README 行号)

> L3: Talk to your own bank data from the terminal. `llmopenfinance` is a web chat with an LLM financial assistant
> L106: The LLM layer is pyllmrouter, which is the only LLM service this project uses
> L194: Pluggy API ──sync──▶ DuckDB (local) ──read-only──▶ tools ◀──tool calls── LLM (any pyllmrouter provider)

## 星数曲线

```mermaid
xychart-beta
    title "fortalbrz/llmopenfinance 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `cdaefc984272` · [字段定义](../../DATASET.md)*
