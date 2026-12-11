# ClickHouse/loom

⭐ 304 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/ClickHouse/loom) · [官网](https://loom.clickhouse.com/docs) · 组织维护

**给编码 agent 提供与代码关联的共享长期记忆与文档检索**

Loom 是一个自托管 MCP 服务器，为编码 agent 提供共享长期记忆、带引用的文档搜索和代码索引；记忆指向具体的文件与符号，agent 编辑代码时自动浮现相关经验教训。数据存储在 ClickHouse，可选 Postgres 存活动记忆。提供 Claude Code、Codex、Cursor 插件与 Python/TypeScript SDK，支持多用户命名空间、角色与 token 的团队部署。默认 Docker 安装，未配置 API key 时使用本地嵌入模型与假 LLM。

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

- 记忆链接到代码符号，代码重构时跟随并标记变更
- MCP server + Claude Code/Codex/Cursor 插件 + Python/TypeScript SDK 多种接入方式
- 自托管于 ClickHouse，支持多用户命名空间与角色 token
- 带引用的文档搜索，支持 PDF/docx/pptx

## 适用场景

- 让编码 agent 跨会话保留并共享项目经验教训
- 多 agent 协作时共享任务上下文与决策记录
- 检索策略、运维手册等文档并获得出处引用

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L48: Loom is an open-source (Apache-2.0), self-hosted MCP server. Agents
> L49: reach it over MCP, HTTP, Python or TypeScript, and memory and the code index are
> L98: - **Memory shared across coding agents.** Plugins load context at session start and

## 星数曲线

```mermaid
xychart-beta
    title "ClickHouse/loom 星数(近 25 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 0 --> 333
    line [8, 16, 55, 103, 135, 149, 166, 167, 173, 179, 191, 197, 226, 240, 245, 248, 253, 259, 263, 268, 278, 284, 294, 304, 304]
```

2026-11-12 8 → 2026-12-11 304（+296）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `0dea699d2274` · [字段定义](../../DATASET.md)*
