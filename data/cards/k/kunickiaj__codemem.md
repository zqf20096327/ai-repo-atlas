# kunickiaj/codemem

⭐ 87 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/kunickiaj/codemem) · [官网](https://codemem.sh) · 个人维护

**为 OpenCode/Claude Code 等 agent 提供跨会话持久编码记忆**

codemem 为 OpenCode、Claude Code、Codex、Pi 编码 agent 提供跨会话、跨机器的持久记忆：自动捕获编码决策、失败路径与仓库陷阱，通过 FTS5 BM25 词法检索与 sqlite-vec 语义检索的混合召回，将相关上下文自动注入后续 prompt。记忆存于本机 SQLite，支持 P2P 同步与团队共享，提供本地 Web 查看器与 MCP 端点。Observer 处理使用用户配置的模型提供方，可能产生费用；Linux 需设置 ONNX Runtime 环境变量。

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

- 自动上下文注入，无需手动搜索即可召回相关记忆
- FTS5 BM25 + sqlite-vec 语义检索的混合召回与重排
- 本地 SQLite 存储，支持 P2P 同步与团队共享
- OpenCode/Claude Code/Codex/Pi 多 agent 共享一个项目级存储

## 适用场景

- 新会话中自动召回此前任务的决策与原因
- 团队间共享仓库陷阱与编码经验
- 在本地 Web UI 浏览捕获的记忆与会话记录

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: codemem is persistent coding memory across sessions, machines, and teammates for OpenCode, Claude Code, Codex, and t
> L13: - **Hybrid retrieval** — FTS5 BM25 lexical search + sqlite-vec semantic search, merged and re-ranked
> L16: - **Multi-agent** — OpenCode, Claude Code, Codex, and pi share one project-scoped store

## 星数曲线

```mermaid
xychart-beta
    title "kunickiaj/codemem 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 81 --> 89
    line [82, 83, 84, 85, 86, 87, 88, 87, 87]
```

2026-11-25 82 → 2026-12-24 87（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b1a8089eefe2` · [字段定义](../../DATASET.md)*
