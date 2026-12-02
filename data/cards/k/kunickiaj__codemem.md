# kunickiaj/codemem

⭐ 84 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/kunickiaj/codemem) · [官网](https://codemem.sh) · 个人维护

**为 OpenCode/Claude Code 等 agent 提供跨会话持久编码记忆**

codemem 是面向 OpenCode、Claude Code、Codex 和 Pi coding agent 的持久化编码记忆工具，捕获会话中的决策、死胡同和仓库陷阱，并在后续 prompt 中自动注入相关上下文。存储采用本地 SQLite，检索融合 FTS5 BM25 词法搜索与 sqlite-vec 语义搜索；支持 P2P 同步在机器与团队成员间共享项目记忆。通过 OpenCode 插件或 Claude Code marketplace 插件安装，内置本地 Web 查看器与 MCP 访问。observer 处理使用用户配置的模型，可能产生 API 费用。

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

- 自动上下文注入：相关记忆无需手动搜索即进入 prompt
- FTS5 BM25 词法 + sqlite-vec 语义的混合检索与重排
- 本地 SQLite 存储，可选 P2P 同步与团队共享
- OpenCode/Claude Code/Codex/Pi 共享同一项目级记忆库

## 适用场景

- 新会话中让 agent 记住此前的架构决策与原因
- 多台机器间同步项目记忆
- 团队成员共享仓库陷阱与修复经验

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17: codemem is persistent coding memory across sessions, machines, and teammates for OpenCode, Claude Code, Codex, and 
> L22: - **Hybrid retrieval** — FTS5 BM25 lexical search + sqlite-vec semantic search, merged and re-ranked
> L113: The observer is the model that turns captured activity into memories. Choose an OpenCode account, an API key, or a

## 星数曲线

```mermaid
xychart-beta
    title "kunickiaj/codemem 星数(近 8 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-26", "2026-12-02"]
    y-axis "stars" 72 --> 85
    line [73, 78, 73, 80, 81, 82, 83, 84]
```

2026-10-30 73 → 2026-12-02 84（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `becdd07024be` · [字段定义](../../DATASET.md)*
