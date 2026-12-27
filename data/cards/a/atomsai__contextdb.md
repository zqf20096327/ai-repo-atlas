# atomsai/contextdb

⭐ 18 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/atomsai/contextdb) · [官网](https://contextdb.ai) · 个人维护

**为 AI agent 提供带可信来源标注的持久记忆引擎**

Python 编写的 agent 记忆层：将事实、经历与会话记忆统一存入 SQLite（Postgres 可选），每条记忆携带认知来源标签（user_stated/agent_inferred/third_party）、置信度与时间有效期；动作前通过 TrustPolicy 门控 recall_for_action，未确认事实标记 requires_confirmation。提供 BM25+向量的 RRF 多图检索、PII 先于嵌入脱敏、哈希链审计日志与类型化 TTL，内置 LangChain/OpenAI Agents/CrewAI/AutoGen 适配器。pip 安装，核心依赖仅 SQLite+NumPy。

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

- 记忆携带认知来源（user_stated/agent_inferred/third_party）与置信度，动作前按 TrustPolicy 门控
- PII 在嵌入前检测并脱敏，写读删均记录哈希链审计日志
- 语义/时间/因果/实体四图检索经 RRF 融合，支持 as-of 时间查询与 supersede
- 内置 LangChain、OpenAI Agents、CrewAI、AutoGen 适配器与 Mem0 迁移工具

## 适用场景

- 为多会话客服 agent 构建可持久化的用户记忆
- 在医疗等高合规场景要求 agent 动作前核验事实可信度
- 需要 PII 脱敏与可审计删除的 agent 记忆存储
- 用时间有效期处理用户偏好变更类记忆更新

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L4:  The unified context layer for AI agents.
> L43: Every memory carries **epistemic provenance** (`user_stated` / `agent_inferred` / `third_party`), **confidence**, *
> L178: Drop ContextDB into whatever stack you already ship. Each adapter is a thin duck-typed wrapper — no hard dependenc

## 星数曲线

```mermaid
xychart-beta
    title "atomsai/contextdb 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-28 18 → 2026-12-27 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `32fca527d79f` · [字段定义](../../DATASET.md)*
