# kunickiaj/codemem

⭐ 88 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/kunickiaj/codemem) · [官网](https://codemem.sh) · 个人维护

**为编码 agent 提供跨会话持久记忆的插件/CLI**

codemem 为 OpenCode、Claude Code、Codex 与 Pi 编码 agent 提供跨会话、跨机器的持久记忆：捕获决策、死路与仓库特有的坑，并在后续提示中自动注入相关上下文。记忆存于本机 SQLite，检索采用 FTS5 BM25 词法加 sqlite-vec 语义混合重排；支持 P2P 同步共享与团队邀请，本地 Web viewer 浏览记忆。observer 处理调用用户配置的模型，可能产生费用；语义运行时固定 CPU 推理。安装途径为 npx 配置或 npm 全局 CLI。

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

- 自动上下文注入：相关记忆无需手动检索即进入 agent 提示
- FTS5 BM25 + sqlite-vec 语义检索的混合重排
- 本地 SQLite 存储，支持 P2P 同步与团队共享
- 本地 Web viewer 浏览记忆、会话与 observer 输出

## 适用场景

- 让编码 agent 在新会话中回忆此前任务的决策与原因
- 在多台机器或团队成员间同步项目记忆
- 同一项目中让 OpenCode、Claude Code、Codex、Pi 共享一套记忆库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17: codemem is persistent coding memory across sessions, machines, and teammates for OpenCode, Claude Code, Codex, and 
> L22: - **Hybrid retrieval** — FTS5 BM25 lexical search + sqlite-vec semantic search, merged and re-ranked
> L23: - **Automatic injection for OpenCode 1 and 2** — the plugin injects context into every prompt, no manual steps; the

## 星数曲线

```mermaid
xychart-beta
    title "kunickiaj/codemem 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-26", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17"]
    y-axis "stars" 81 --> 88
    line [82, 83, 84, 85, 86, 87, 87]
```

2026-11-18 82 → 2026-12-17 87（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d9b273168598` · [字段定义](../../DATASET.md)*
