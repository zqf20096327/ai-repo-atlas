# loyeruio/amem

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/loyeruio/amem) · 个人维护 · 中文 README

**给 AI 编码代理提供本地统一记忆层的 MCP 记忆中枢**

Amem (Agent Memory) 是面向 AI 编码代理的本地记忆中枢：以单个 Rust 二进制提供 SQLite (WAL 模式) 与 Markdown Wiki 构成的本地工作区，通过 stdio MCP 让 Claude Code、Codex、Cursor、Gemini CLI 等客户端共享会话检索与保存的记忆，可从记忆条目跳回原始对话轮次；提供 WebGL 3D 记忆图谱可视化、项目笔记与决策历史、AI Impressions 观察生成（需配置语言模型）。无需 Docker、Postgres、Neo4j、Qdrant 或 Python。默认本地存储，可通过可选 Hub 跨设备同步。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个 Rust 二进制 + 本地 SQLite WAL 与 Markdown Wiki，无需 Docker/Postgres/Neo4j/Qdrant/Python
- 通过 MCP 让多个编码客户端（Claude Code/Codex/Cursor/Gemini CLI）共享同一记忆层
- 记忆条目可链接回原始对话轮次，本地查询无需配置模型
- WebGL 3D 星图展示记忆召回路径与关联

## 适用场景

- 在 Codex/Cursor 中接续 Claude Code 未完成的任务上下文
- 回溯项目决策的原始对话与验证依据
- 把已完成的任务整理成带出处的 Wiki 页面
- 保存跨仓库复用的修复经验与协作偏好

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L6:  Amem (Agent Memory) — The Unified Memory Hub for AI Agents.
> L7:  Pick up in Codex, Cursor, or Cline where you left off in Claude Code. Amem gives them one local memory layer over M
> L20: - **One Rust binary.** The local workspace uses SQLite in WAL mode and a Markdown Wiki, without Docker, Postgres, N

## 星数曲线

```mermaid
xychart-beta
    title "loyeruio/amem 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c4e3eb410f4c` · [字段定义](../../DATASET.md)*
