# cruxible-ai/cruxible

⭐ 18 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/cruxible-ai/cruxible) · [官网](https://cruxible.ai) · 组织维护

**为 AI agent 提供本地优先、Git 支撑的共享状态引擎**

Cruxible 是一个本地优先、以 Git 为存储的状态引擎，让 agent 维护对世界持续更新的共享理解。核心机制：类型化 claim 的原子事务写入、Markdown 章节引用与漂移检测、基于依赖的任务联动标记，以及由授权 Python pipeline 执行的确定性检查（不消耗 LLM token）。提供 Python SDK、CLI、MCP 服务器与 Agent Skills 四种接入方式，支持单主体直写或双主体独立审批的提案流。要求 Python 3.11+ 与 Git，支持 Linux/macOS/Windows(WSL2)。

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

- 类型化 claim + 引用的原子事务写入，Git 支撑全部状态历史
- 依赖变更自动标记受影响的任务（cx.next()）供 agent 处理
- 确定性 Python pipeline 不消耗 LLM token，支持 plan/test/stage/replay
- Python SDK、CLI、MCP、Agent Skills 四种接入方式

## 适用场景

- 让编码 agent 跨会话共享项目决策状态与出处
- 数据源变更后自动识别需要复核的决策与任务
- 以独立审批提案流约束 agent 的自主写入边界

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L21: **The state layer behind autonomous agents.**
> L25: When files, data feeds or model outputs change, Cruxible tracks which decisions depend on them, runs authorized Pyt
> L213: - **MCP** · Configure your client to run `uvx cruxible mcp`

## 星数曲线

```mermaid
xychart-beta
    title "cruxible-ai/cruxible 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-13", "2026-12-21"]
    y-axis "stars" 16 --> 19
    line [18, 17, 18, 18]
```

2026-11-22 18 → 2026-12-21 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `b8ccbbbb1aaf` · [字段定义](../../DATASET.md)*
