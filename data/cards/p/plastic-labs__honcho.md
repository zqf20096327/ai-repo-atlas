# plastic-labs/honcho

⭐ 8,403 · Python · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/plastic-labs/honcho) · [官网](https://honcho.dev/docs) · 组织维护

**为构建有状态 agent 提供记忆基础设施的库与服务**

Honcho 提供面向 agent 的记忆基础设施：按 Store→Reason→Query→Inject 循环，把消息/事件存入 session，后台推理生成 peer 表示，再通过 Chat、representation、hybrid search（BM25+向量）等 API 取回结果注入任意 LLM 调用。核心抽象为 Workspace/Peer/Session/Scope/Message，人与 AI 均为一等 peer，支持跨 peer 视角建模。可通过托管 API、CLI 本地栈（Docker 起 API/deriver/Postgres/Redis）或 FastAPI 自托管使用；提供 Python/TypeScript SDK 及多个编码 agent 的插件与 MCP 接入。注意后台推理为异步，新消息需等待才反映到查询。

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

- Store→Reason→Query→Inject 的记忆循环，后台异步推理生成 peer 表示
- 混合检索：BM25 + 向量的 peer/session/workspace 级搜索
- Python/TypeScript SDK，输出可直接转为 OpenAI/Anthropic 消息格式
- 为 Claude Code、Codex、Cursor、OpenClaw 等 agent 提供官方插件与 MCP 服务器

## 适用场景

- 给编码 agent（Claude Code/Cursor 等）加持久共享记忆
- 在自有产品中保存用户交互历史并查询用户画像与上下文
- 多 agent/多参与者会话中维护各自视角的记忆
- 本地或自托管运行个人记忆栈

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Honcho is memory infrastructure for building stateful agents that understand changing people, agents, groups, pro
> L46: 4. **Inject** — drop the result into any LLM call or agent framework.
> L102: Honcho ships a first-party memory plugin for every major coding agent. They all read the same

## 星数曲线

```mermaid
xychart-beta
    title "plastic-labs/honcho 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 7978 --> 8441
    line [8016, 8054, 8073, 8100, 8116, 8121, 8133, 8150, 8167, 8186, 8200, 8209, 8222, 8235, 8251, 8279, 8304, 8315, 8323, 8329, 8351, 8370, 8383, 8393, 8397, 8403, 8403]
```

2026-11-08 8,016 → 2026-12-08 8,403（+387）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b48d93338ed0` · [字段定义](../../DATASET.md)*
