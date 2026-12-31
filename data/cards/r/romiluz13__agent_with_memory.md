# romiluz13/agent_with_memory

⭐ 20 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/romiluz13/agent_with_memory) · [官网](https://romiluz13.github.io/agent_with_memory/) · 个人维护

**给 LangChain agent 加可查看、更正、删除的用户记忆库**

面向 LangChain agent 的 MongoDB 记忆层：每轮对话后用第二个小模型调用抽取持久事实，下一轮按词义混合检索注入请求（≤20 条）。提供用户事实的查看、更正与删除流程，删除会连带移除来源消息与 LangGraph checkpoints。限制：仅支持 MongoDB 8.0+ 副本集与 Search、Python 3.12+、仅在 Linux 上试过，无用户端管理界面需自建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 删除事实时连带清理来源消息与 LangGraph checkpoints
- 词义混合向量检索选取注入的事实（可接 voyage-4 向量）
- 提供自检命令，逐条输出 PASS/FAIL/UNKNOWN 验证承诺
- 明确的「何时不适用」清单与遗忘边界说明

## 适用场景

- 给多轮对话的 LangChain agent 加跨会话用户记忆
- 按隐私要求让用户查看并删除 agent 对他们的记忆
- 用自检命令验证自己部署中删除流程是否兑现

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: For LangChain agents, on MongoDB. Delete removes the fact, the messages it came from and the LangGraph checkpoints t
> L29: This library is for LangChain agents, and stores in MongoDB. The facts from what a user says in one conversation ar
> L45: LangGraph's MongoDBStore keeps the latest value of a key. We need the history of a fact, search by words and meanin

## 星数曲线

```mermaid
xychart-beta
    title "romiluz13/agent_with_memory 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-12-28 19 → 2026-12-31 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `f7dfe01a79b0` · [字段定义](../../DATASET.md)*
