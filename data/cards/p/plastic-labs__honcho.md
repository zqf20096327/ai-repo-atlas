# plastic-labs/honcho

⭐ 8,593 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/plastic-labs/honcho) · [官网](https://honcho.dev/docs) · 组织维护

**为有状态 AI agent 提供记忆基础设施的库与服务**

面向 agent 开发者的记忆基础设施：将消息与事件存储在 session 上，后台推理生成对每个 peer（人或 agent）的表示，再通过 chat、search（BM25+向量混合）、representation、context 等 API 查询并注入任意 LLM 调用。提供托管服务（api.honcho.dev）、本地 CLI 栈（API+deriver+Postgres+Redis）与 FastAPI 自托管三种运行方式；配 Python/TypeScript SDK、CLI，以及为 Claude Code、Cursor、Codex 等编码 agent 提供的插件/MCP 集成。后台推理为异步，新增消息需等待后可查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- peer 中心模型：对人、agent、群组、项目、想法随时间变化的表示
- 存储-后台推理-查询-注入四步循环，混合检索（BM25+向量）
- 托管服务/本地 CLI 栈/FastAPI 自托管三种部署方式
- 为一组编码 agent 提供第一方记忆插件与 MCP 服务器

## 适用场景

- 给我的编码 agent 添加跨会话的持久记忆
- 在产品中接入 Python/TypeScript SDK 记忆 API
- 自托管记忆服务器供多个 agent 共享同一记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Honcho is memory infrastructure for building stateful agents that understand changing people, agents, groups, pro
> L13: Store messages and events, let Honcho reason in the background, then query peer representations, session context, s

## 星数曲线

```mermaid
xychart-beta
    title "plastic-labs/honcho 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 8217 --> 8627
    line [8251, 8279, 8304, 8315, 8323, 8329, 8351, 8370, 8383, 8393, 8397, 8403, 8421, 8448, 8458, 8469, 8477, 8491, 8502, 8510, 8534, 8547, 8564, 8571, 8583, 8588, 8593]
```

2026-11-25 8,251 → 2026-12-24 8,593（+342）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a59a7cfb11b1` · [字段定义](../../DATASET.md)*
