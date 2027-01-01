# catfish-1234/sessionmem

⭐ 10 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/catfish-1234/sessionmem) · [官网](https://www.npmjs.com/package/sessionmem) · 个人维护

**给 AI 编码助手提供本地跨会话记忆的 MCP 服务器**

sessionmem 是一个 MCP 服务器，在会话间存储决策、警告与项目上下文，数据保存在本地单个 SQLite 文件中，默认离线运行、无需账号。默认检索使用 SQLite FTS5 BM25 加实体重叠，可选本地 MiniLM 模型补充语义候选。安装命令自动发现并配置 Claude Code、Cursor、Codex 等宿主，注册 MCP 并写入指导文件；Claude Code 通过 hooks 自动捕获与加载记忆，其余宿主调用 MCP 工具。内置密钥脱敏与 90 天保留清理策略。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨会话持久记忆，存储在本机单个 SQLite 文件，可备份/迁移/删除
- 默认 BM25 离线检索，可选本地 MiniLM 语义候选，查询不联网
- 内置密钥脱敏（API key、token、password 赋值等模式）与自动过期清理
- CLI 覆盖安装自检（doctor）、搜索、实体、手动记忆增删改及本地 Web 查看器

## 适用场景

- 新开会话时自动载入项目此前记录的决策与已知坑
- 在 Claude Code、Cursor、Codex 等多个工具间共享同一份项目记忆
- 需要记忆数据完全留在本机、不依赖云服务的团队

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L20: `sessionmem` is an MCP server that stores decisions, warnings, and project context across sessions. Claude Code hoo
> L22: Default retrieval uses SQLite FTS5 BM25 and entity overlap. An optional
> L30: ## Quickstart

## 星数曲线

```mermaid
xychart-beta
    title "catfish-1234/sessionmem 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3a49addfba90` · [字段定义](../../DATASET.md)*
