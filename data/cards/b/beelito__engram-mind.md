# beelito/engram-mind

⭐ 13 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/beelito/engram-mind) · [官网](https://beelito.github.io/engram-mind/) · 个人维护

**为 AI 编码 agent 提供本地长期记忆的 MCP 服务器与 Python 库**

Engram 是一个面向 AI agent 的长期记忆层：笔记按使用强度增强或衰减、相互关联，并保留全部历史版本，可按任意日期回溯过去状态。核心是 brain 风格的 Cortex 对象存储（shape+record 编码、位图索引、时间旅行、分支合并）。通过 engram-mcp 以 Model Context Protocol 对 Claude Code、Claude Desktop 等 MCP 客户端提供 Briefing 与 Recall 能力。检索默认 BM25，可选 fastembed 语义搜索与本地重排序模型。运行于本地，无必需依赖，Python 3.10+，MIT 许可，当前为原型（0.12.0）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 Cortex 存储的记忆增强/衰减与时间旅行（as_of 回溯任意历史版本）
- 通过 engram-mcp 以 MCP 协议接入 Claude Code、Claude Desktop 等 MCP 客户端
- 可选 fastembed（bge-small）语义搜索与本地重排序，无需云端调用
- 附带 LongMemEval、LoCoMo、PersonaMem 基准测试脚本

## 适用场景

- 为编码 agent 提供跨会话的长期事实与决策记忆
- 在 token 预算内为新会话生成上下文简报
- 查询项目笔记在任一历史日期的状态
- 本地运行记忆层而不依赖云端 embedding 服务

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L213: `engram.Mind` is a long-term memory for AI assistants built on a cortex, and
> L214: `engram-mcp` serves it over the Model Context Protocol (MCP), so any MCP
> L7: dependencies, and plugs into Claude Code, Claude Desktop or any MCP client.

## 星数曲线

```mermaid
xychart-beta
    title "beelito/engram-mind 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 7 --> 14
    line [8, 10, 12, 13, 13]
```

2026-12-18 8 → 2026-12-24 13（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2d557924d150` · [字段定义](../../DATASET.md)*
