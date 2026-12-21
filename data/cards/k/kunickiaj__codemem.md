# kunickiaj/codemem

⭐ 88 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/kunickiaj/codemem) · [官网](https://codemem.sh) · 个人维护

**为 OpenCode/Claude Code 等 agent 提供跨会话持久编码记忆**

codemem 是面向 OpenCode、Claude Code、Codex 与 Pi 编码 agent 的持久化记忆工具：自动捕获会话中的决策、死路与仓库特定陷阱，存入本地 SQLite，并在后续 prompt 中自动注入相关上下文。检索采用 FTS5 BM25 词法搜索与 sqlite-vec 语义搜索混合重排；支持多 agent 共享同一项目级存储、P2P 跨机器同步、本地 Web 查看器、MCP 远程访问与自动纠正过时记忆。依赖 Node.js 24.15+，observer 处理使用用户配置的模型并可能产生调用费用。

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

- 自动上下文注入：相关记忆无需手动搜索即进入 prompt
- FTS5 BM25 + sqlite-vec 语义搜索的混合检索与重排
- 本地优先的 SQLite 存储，支持 P2P 同步与团队共享
- 以插件/MCP 形式接入 OpenCode、Claude Code、Codex、Pi 四个 host

## 适用场景

- 跨会话保留项目决策与踩坑记录，避免重复推理
- 多台机器或队友之间同步项目记忆
- 在本地 Web 界面浏览 agent 会话与捕获的记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: codemem is persistent coding memory across sessions, machines, and teammates for OpenCode, Claude Code, Codex, and t
> L14: - **Automatic injection for OpenCode 1 and 2** — the plugin injects context into every prompt, no manual steps; the
> L16: - **Multi-agent** — OpenCode, Claude Code, Codex, and pi share one project-scoped store

## 星数曲线

```mermaid
xychart-beta
    title "kunickiaj/codemem 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-21"]
    y-axis "stars" 81 --> 89
    line [82, 83, 84, 85, 86, 87, 88, 88]
```

2026-11-22 82 → 2026-12-21 88（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `67efe3ad495d` · [字段定义](../../DATASET.md)*
