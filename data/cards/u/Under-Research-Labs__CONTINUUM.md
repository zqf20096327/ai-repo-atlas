# Under-Research-Labs/CONTINUUM

⭐ 28 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/Under-Research-Labs/CONTINUUM) · [官网](https://continuum-nu-six.vercel.app) · 组织维护 · 中文 README

**为长时运行 AI agent 提供可验证崩溃恢复与状态持久化**

CONTINUUM 以 Python 库与 CLI/MCP 服务器形式，为长时运行 AI agent 提供持久化任务状态与崩溃恢复：语义检查点（非对话记录）、拒绝重复副作用的幂等操作账本、哈希链防篡改事件日志，并通过 deny-by-default 的 MCP 服务器暴露。恢复前对每个检查点组件做独立环境重验证，代理自报进度标记为需复核。支持 SQLite/Postgres 存储、多种 agent 框架适配器与编码类 CLI 的 hooks 接入，核心库仅依赖 pydantic。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语义检查点：紧凑、带版本、可检查的任务状态表示
- 幂等操作账本拒绝重复副作用，不确定项进入对账流程
- 哈希链事件日志（60 种事件类型）支持完整性校验
- 框架适配器覆盖 Generic Python、OpenAI Agents SDK、LangGraph、LangChain

## 适用场景

- 长任务 agent 崩溃后从检查点恢复而不重放全部工作
- 为编码类 CLI 会话自动留档并拦截未声明的副作用
- 跨模型切换时验证任务状态仍可在当前环境中继续

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L6:  log, all exposed as a deny-by-default MCP server. Framework-agnostic,
> L34: - **Semantic checkpoints**: a compact, versioned representation of what the agent needs to continue, not a conversa
> L134: |Harness|How does the agent call tools and make progress toward a goal?|Outside CONTINUUM. Wiring points ship in `
> L166: |Framework adapters|Generic Python, OpenAI Agents SDK, LangGraph, and LangChain integrations|

## 星数曲线

```mermaid
xychart-beta
    title "Under-Research-Labs/CONTINUUM 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-12-16", "2026-12-19", "2026-12-20"]
    y-axis "stars" 25 --> 29
    line [27, 26, 27, 28, 28]
```

2026-11-21 27 → 2026-12-20 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d0bc450db8fb` · [字段定义](../../DATASET.md)*
