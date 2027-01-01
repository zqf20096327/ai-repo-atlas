# itallstartedwithaidea/ContextOS

⭐ 32 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/itallstartedwithaidea/ContextOS) · [官网](https://itallstartedwithaidea.com/work/contextos/) · 个人维护

**为 AI agent 提供记忆/路由/规划能力的统一 MCP 服务器与 CLI**

以 Python 包形式安装的 MCP 服务器与 contextos 命令行工具，为 AI agent 提供上下文管理：14 个 MCP 工具、SQLite 文件记忆存储与关键词检索、按数据变化频率分类的检索路由、计划版本与回滚、带缓存与重试的工具执行器，以及响应前规则式检查钩子。当前为 alpha（0.2.1）；网页/文档搜索、向量与 BM25 索引、实体图等功能代码在位但尚未生效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单个 MCP 服务器提供 14 个工具
- 记忆保存至 SQLite 并按关键词匹配检索
- 按 Live/Warm/Cold 数据变化频率选择检索策略并自动回退
- 计划版本管理与回滚、工具执行缓存与重试

## 适用场景

- 为接入 MCP 的 agent 提供跨会话记忆
- 管理多数据源的检索索引新鲜度
- 为 agent 执行过程提供计划版本与回滚

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: > **The unified context intelligence layer for AI agents.**
> L21: **Working:** the MCP server (14 tools), the `contextos` command, memory saved to a SQLite file and searched by matc
> L97: The foundational standard for tool execution and context protocol. ContextOS adopts MCP as its native schema and is

## 星数曲线

```mermaid
xychart-beta
    title "itallstartedwithaidea/ContextOS 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 29 --> 33
    line [30, 31, 32, 32]
```

2026-12-03 30 → 2027-01-01 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8cf83d4dfebc` · [字段定义](../../DATASET.md)*
