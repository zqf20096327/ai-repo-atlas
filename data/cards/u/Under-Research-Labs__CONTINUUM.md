# Under-Research-Labs/CONTINUUM

⭐ 34 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Under-Research-Labs/CONTINUUM) · [官网](https://continuum-nu-six.vercel.app) · 组织维护 · 中文 README

**为长时运行 AI Agent 提供语义检查点与崩溃恢复的基础设施**

CONTINUUM 将 Agent 的持久任务状态与临时 LLM 上下文分离，用语义检查点（非对话记录）保存恢复所需的最小验证信息。核心机制包括幂等动作账本（拒绝重复副作用）、哈希链防篡改事件日志、恢复前对当前环境做独立重校验，以及溯源标记（Agent 自报进度标记为 REQUIRES_REVIEW）。全部能力以默认拒绝的 MCP server 暴露，并通过适配器对接编码类 CLI 与 Python 框架。面向构建长任务 Agent 的开发者，需 Python 3.11+，核心运行时仅依赖 pydantic。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语义检查点 + 恢复前环境重校验，过期沿依赖图传播
- 幂等动作账本在副作用触发前拒绝未声明调用（enforcing gate）
- 哈希链事件日志（60 种事件类型）支持完整性验证
- deny-by-default MCP server（14 个工具）与框架适配器

## 适用场景

- Agent 崩溃后从检查点恢复而不重放全部工作
- 编码类 CLI 任务中断后开新会话续接可执行步骤
- 对 Agent 副作用做声明式管控与审计追溯

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L6:  log, all exposed as a deny-by-default MCP server. Framework-agnostic,
> L130: Four concerns overlap in every long-running agent. CONTINUUM owns only the last one and touches the other three th
> L166: |Framework adapters|Generic Python, OpenAI Agents SDK, LangGraph, and LangChain integrations|

## 星数曲线

```mermaid
xychart-beta
    title "Under-Research-Labs/CONTINUUM 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 25 --> 35
    line [26, 27, 28, 31, 33, 34, 34]
```

2026-11-27 26 → 2026-12-26 34（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1642b0813d59` · [字段定义](../../DATASET.md)*
