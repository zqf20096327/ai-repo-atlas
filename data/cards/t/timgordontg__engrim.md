# timgordontg/engrim

⭐ 307 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/timgordontg/engrim) · [官网](https://engrim.dev) · 个人维护

**给 AI 编码 agent 提供跨工具共享的本地情景记忆库**

以本地 SQLite 文件为存储的项目级情景记忆引擎：在 agent 启动时注入约 4,000 字符的高优先级记忆包，通过 MCP 工具与生命周期钩子记录架构决策与项目状态，用 bm25+model2vec 混合检索按需召回。为 Google Antigravity、Claude Code、Cursor、Codex CLI、Copilot CLI、OpenCode、Windsurf 提供自动检测与逐平台 setup 命令，附 engrim doctor 自检修复。数据全部本地存储，无遥测与云同步；语义检索依赖首次运行下载的 model2vec 模型，可用环境变量关闭。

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

- 单一本地 SQLite 存储在多 agent 环境间共享项目记忆
- 启动时注入 ~4k 字符记忆包，支持 /clear 后无损恢复
- engrim setup 自动检测已装环境并配置 hooks 与 MCP
- bm25+model2vec 混合检索，ENGRIM_EMBED=off 可仅用词法

## 适用场景

- 在同一代码库上切换不同 AI 编码工具时保留架构决策
- 清空会话上下文后无需重新解释项目规则
- 希望 agent 记忆数据仅存本地、不发送到第三方 API

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: A local-first, project-scoped SQLite memory engine that allows developers to freely switch between models and envir
> L19: **Engrim** is the universal, cross-model episodic memory standard engineered specifically for autonomous AI coding 
> L43: 2. **Capture**: As the agent works, it records architectural decisions via MCP (`engrim_add`) or lifecycle hooks au

## 星数曲线

```mermaid
xychart-beta
    title "timgordontg/engrim 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-17"]
    y-axis "stars" 302 --> 308
    line [305, 304, 303, 304, 305, 306, 307, 307]
```

2026-11-18 305 → 2026-12-17 307（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `3751413cef70` · [字段定义](../../DATASET.md)*
