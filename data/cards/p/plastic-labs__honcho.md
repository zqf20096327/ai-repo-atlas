# plastic-labs/honcho

⭐ 8,636 · Python · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/plastic-labs/honcho) · [官网](https://honcho.dev/docs) · 组织维护

**给有状态 agent 提供跨会话记忆的基础设施库**

提供消息与事件存储、后台推理、按 peer 检索的 agent 记忆基础设施：workspaces-peers-sessions-messages 的数据模型，后台进程从对话中抽取结论并构建每个 peer 的表示，可查询聊天、混合检索（BM25+向量）、上下文与自然语言答案。提供 Python/TypeScript SDK、CLI、托管服务（api.honcho.dev）、本地栈（honcho start）与自托管 FastAPI 服务器。后台推理为异步，新写入的消息需等待才会反映到查询结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- store→reason→query→inject 的记忆循环，结论抽取而非仅 chunk 匹配
- peer 中心模型：人、agent、群组、项目、想法均为一等实体
- 为 Claude Code、Cursor、Codex、OpenClaw 等提供第一方记忆插件与 MCP 服务器
- Python/TypeScript SDK、CLI、托管/本地/自托管三种运行方式

## 适用场景

- 给编码 agent 加持久记忆，多个 agent 共享同一份记忆
- 在产品中为用户与会话维护跨对话的用户画像
- 多参与者（人+AI）会话的上下文管理与召回
- 自托管一套独立部署的记忆服务

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Honcho is memory infrastructure for building stateful agents that understand changing people, agents, groups, pro
> L13: Store messages and events, let Honcho reason in the background, then query peer representations, session context, s
> L46: 4. **Inject** — drop the result into any LLM call or agent framework.

## 星数曲线

```mermaid
xychart-beta
    title "plastic-labs/honcho 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 8299 --> 8666
    line [8329, 8351, 8370, 8383, 8393, 8397, 8403, 8421, 8448, 8458, 8469, 8477, 8491, 8502, 8510, 8534, 8547, 8564, 8571, 8583, 8588, 8593, 8601, 8606, 8611, 8617, 8636]
```

2026-12-01 8,329 → 2026-12-30 8,636（+307）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `70a379b60ddb` · [字段定义](../../DATASET.md)*
