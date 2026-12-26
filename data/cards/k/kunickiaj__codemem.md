# kunickiaj/codemem

⭐ 87 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/kunickiaj/codemem) · [官网](https://codemem.sh) · 个人维护

**为 OpenCode/Claude Code 等编码 Agent 提供跨会话持久记忆**

codemem 是面向 OpenCode、Claude Code、Codex 与 Pi 编码 Agent 的持久化记忆工具：捕获会话中的决策、失败尝试与仓库专属陷阱，存入本机 SQLite，并在后续 prompt 中自动注入相关上下文。检索采用 FTS5 BM25 词法搜索与 sqlite-vec 语义搜索合并重排；支持 P2P 同步在多机与队友间共享项目记忆。以 npm 包分发，经 npx setup 配置为 OpenCode 插件，observer 处理使用用户配置的模型并可能产生 API 费用。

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

- 自动上下文注入：相关记忆无需手动检索即进入 prompt
- FTS5 BM25 + sqlite-vec 混合检索并重排
- 本地 SQLite 存储，可选 P2P 同步与队友共享
- OpenCode 1/2、Claude Code、Codex、Pi 共享同一项目级记忆库

## 适用场景

- 让编码 Agent 记住跨会话的架构决策与踩坑记录
- 多台机器间同步某项目的 AI 编码记忆
- 团队内共享仓库专属知识

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: codemem is persistent coding memory across sessions, machines, and teammates for OpenCode, Claude Code, Codex, and t
> L13: - **Hybrid retrieval** — FTS5 BM25 lexical search + sqlite-vec semantic search, merged and re-ranked
> L15: - **Claude Code plugin support** — install from the codemem marketplace source

## 星数曲线

```mermaid
xychart-beta
    title "kunickiaj/codemem 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-23", "2026-12-26"]
    y-axis "stars" 82 --> 89
    line [83, 84, 85, 86, 87, 88, 87, 87]
```

2026-11-27 83 → 2026-12-26 87（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `03dab73856a2` · [字段定义](../../DATASET.md)*
