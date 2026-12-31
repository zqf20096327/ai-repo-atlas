# nkopylov/hindsight-go-port

⭐ 3 · Go · MIT · 推送 2026-12-28 · [GitHub](https://github.com/nkopylov/hindsight-go-port) · 个人维护

**Hindsight agent 记忆服务器的非官方 Go 移植版**

将 Hindsight 1.4.1 的 API 服务器移植为 Go 实现：保持相同的 HTTP API、MCP 工具与 Postgres 模式，运行相同算法与提示词。提供 retain/recall/reflect 三类记忆操作，按 bank 分隔记忆与知识库（支持文本、Office、PDF、音视频文件检索）。提供性能与质量对照数据、与上游差异清单、迁移检查工具 hindsight-admin/check-switch，并注明部分功能未移植（Web UI、llamacpp provider、Oracle 后端等）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 与 Hindsight 1.4.1 相同的 HTTP API、MCP 工具与 Postgres 模式
- MCP over HTTP 暴露 54 个工具，绑定 bank 的 41 工具端点
- 内置 embeddings/reranker 模型，CPU 运行，启动下载
- 提供迁移检查命令 check-switch 与 572 项上游系统测试对照

## 适用场景

- 为 AI agent 提供长期记忆的存取与问答服务
- 在保持数据库模式兼容的前提下替换 Python 版 Hindsight 服务器
- 通过 MCP 让 Claude/Codex 等 agent 客户端接入记忆库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: An unofficial Go port (fork) of Hindsight, the agent memory server by
> L14: What it does: an agent stores what it learns with `retain`, finds it again with `recall`, and asks questions of
> L158: The server speaks MCP over streamable HTTP on the API port:

## 星数曲线

```mermaid
xychart-beta
    title "nkopylov/hindsight-go-port 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5cbc1e592bc7` · [字段定义](../../DATASET.md)*
