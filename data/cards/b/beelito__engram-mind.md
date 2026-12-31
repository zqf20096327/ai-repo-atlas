# beelito/engram-mind

⭐ 13 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/beelito/engram-mind) · [官网](https://beelito.github.io/engram-mind/) · 个人维护

**给 AI 编码 agent 提供本地长期记忆的 MCP 服务器**

基于 Python 的长期记忆存储，模拟大脑的强化/遗忘/关联机制：笔记随使用变强、闲置衰减，每次更新保留版本，可按历史日期回溯重建记录。通过 engram-mcp 以 Model Context Protocol 对外服务，供 Claude Code、Claude Desktop 等 MCP 客户端读写，记忆单元为带类型、状态与标签的 Note。提供 briefing、BM25 检索加可选语义搜索（fastembed）、压缩位图索引与 fork/merge 等能力。当前为原型阶段（0.14.0），文件格式可能变化。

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

- 笔记随使用强化、闲置衰减（默认半衰期 30 天），所有变更保留版本并支持按时间回溯
- 通过 MCP 服务记忆，接入 Claude Code、Claude Desktop 等 MCP 客户端
- BM25 检索可混合可选语义搜索（bge-small/fastembed）与本地重排序
- 纯 Python 运行，无可选加速器时结果一致；append-only 文件 + 内存映射存储

## 适用场景

- 为 Claude Code 等 MCP 客户端的项目会话提供跨会话长期记忆
- 以约 1/12 的 token 量为 agent 提供项目笔记要点而非整文件阅读
- 查询项目笔记在任意过去日期的状态（时间旅行回溯）

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L216: `engram.Mind` is a long-term memory for AI assistants built on a cortex, and
> L217: `engram-mcp` serves it over the Model Context Protocol (MCP), so any MCP
> L156: A prototype (0.14.0): 369 tests pass, the file format may still change, and it

## 星数曲线

```mermaid
xychart-beta
    title "beelito/engram-mind 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-31"]
    y-axis "stars" 7 --> 14
    line [8, 10, 12, 13, 13]
```

2026-12-18 8 → 2026-12-31 13（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0e75700d2920` · [字段定义](../../DATASET.md)*
