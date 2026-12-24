# timgordontg/engrim

⭐ 309 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/timgordontg/engrim) · [官网](https://engrim.dev) · 个人维护

**为 AI 编码代理提供跨模型共享的本地情景记忆引擎**

本地 SQLite 记忆引擎，为 Google Antigravity、Claude Code、Cursor、Codex CLI、GitHub Copilot CLI、OpenCode、Windsurf 等 AI 编码环境提供项目级情景记忆。启动时注入约 4k 字符的高优先级记忆包，代理工作过程中通过 MCP（engrim_add）与生命周期钩子记录决策，检索采用 bm25+model2vec 混合方式。数据存于 ~/.engrim/memory.db（WAL 模式，POSIX 0600），无遥测与云同步。engrim setup 自动检测已装环境并接线钩子与 MCP，engrim doctor 提供完整性检查与路径自修复。需 Python 3.10+。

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

- 一个本地 SQLite 存储在多代理环境间共享记忆
- bm25+model2vec 混合检索，约 30ms 返回
- /clear 后由 memory.db 无损恢复上下文（Continue-As-Clear）
- engrim doctor 自检并修复失效的钩子/MCP 配置

## 适用场景

- 在同一代码库上切换 Claude Code、Cursor、Codex 等工具时保留架构决策
- 清理会话后无需重新解释项目规则与状态
- 离线/私有环境下避免把代码上下文发往第三方记忆 API

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: A local-first, project-scoped SQLite memory engine that allows developers to freely switch between models and envir
> L19: **Engrim** is the universal, cross-model episodic memory standard engineered specifically for autonomous AI coding 
> L43: 2. **Capture**: As the agent works, it records architectural decisions via MCP (`engrim_add`) or lifecycle hooks au

## 星数曲线

```mermaid
xychart-beta
    title "timgordontg/engrim 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 302 --> 310
    line [305, 304, 303, 304, 305, 306, 307, 308, 309, 309]
```

2026-11-25 305 → 2026-12-24 309（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d2d57aad3195` · [字段定义](../../DATASET.md)*
