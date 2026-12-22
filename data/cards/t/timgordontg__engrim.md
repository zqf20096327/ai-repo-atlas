# timgordontg/engrim

⭐ 308 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/timgordontg/engrim) · [官网](https://engrim.dev) · 个人维护

**为 AI 编码 agent 提供跨模型本地情景记忆的 SQLite 引擎**

Engrim 是一个本地优先、按项目隔离的 SQLite 记忆引擎，为 Google Antigravity、Claude Code、Cursor、Codex CLI、GitHub Copilot CLI、OpenCode、Windsurf 等 agent 环境提供统一的情景记忆层。启动时向上下文注入约 4k 字符的高优先级记忆包；通过 MCP 工具或生命周期钩子记录架构决策并追踪来源 agent；用 bm25+model2vec 混合检索按需召回；支持 /clear 后从 memory.db 恢复状态。数据完全存储在本地，无遥测与云同步。提供 pip 安装与 engrim setup 自动检测配置、engrim doctor 诊断修复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一本地 SQLite 存储（~/.engrim/memory.db）跨多个 agent 环境共享记忆
- 启动注入约 4k 字符记忆包，支持 /clear 后零丢失恢复
- bm25 + model2vec 混合检索与 origin_agent 来源追踪
- engrim setup 自动检测已装环境并配置钩子/MCP，engrim doctor 自修复诊断

## 适用场景

- 在同一代码库上切换不同 AI 编码工具而不丢失架构决策与项目状态
- 清理聊天会话后继续开发而无需重新解释规则
- 本地保存项目记忆，避免代码与约束发送到云端记忆服务

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: **The Universal Cross-Model & Cross-Agent Episodic Memory Standard.**
> L13: A local-first, project-scoped SQLite memory engine that allows developers to freely switch between models and envir
> L42: 1. **Boot**: When your agent starts or a prompt is submitted, `engrim` injects the top-priority memory pack (~4k ch
> L44: 3. **Recall & Minder**: Hybrid lexical (`bm25`) + vector (`model2vec`) search retrieves relevant records on demand 

## 星数曲线

```mermaid
xychart-beta
    title "timgordontg/engrim 星数(近 9 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-20", "2026-12-22"]
    y-axis "stars" 302 --> 309
    line [305, 304, 303, 304, 305, 306, 307, 308, 308]
```

2026-11-23 305 → 2026-12-22 308（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `93da68821bb1` · [字段定义](../../DATASET.md)*
