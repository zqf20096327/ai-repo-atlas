# kunickiaj/codemem

⭐ 84 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/kunickiaj/codemem) · [官网](https://codemem.sh) · 个人维护

**为 OpenCode/Claude Code 等 AI 编码代理提供跨会话持久记忆**

codemem 是面向编码代理的持久记忆工具：捕获会话中的决策、死路与仓库特定陷阱，存入本地 SQLite，后续提示中自动注入相关上下文。检索采用 FTS5 BM25 词法搜索与 sqlite-vec 语义搜索混合合并重排序；支持 OpenCode、Claude Code、Codex、Pi 四个代理共享同一项目记忆库，带本地 Web 查看器、可选 P2P 同步与 OAuth 保护的远程 MCP 访问。依赖 Node.js 24.15+；观察者处理走用户配置的模型提供方，可能产生费用。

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

- 自动上下文注入：相关记忆无需手动搜索即进入提示
- FTS5 BM25 + sqlite-vec 语义搜索混合检索
- 本地 SQLite 存储，可选 P2P 同步与团队共享
- OpenCode/Claude Code/Codex/Pi 共享单一项目记忆库，含内置 Web 查看器

## 适用场景

- 让编码代理在新会话中记得上次的技术决策与原因
- 团队间共享某项目的编码陷阱与经验
- 多台机器间同步项目记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17: codemem is persistent coding memory across sessions, machines, and teammates for OpenCode, Claude Code, Codex, and 
> L19: - **Automatic context injection** — relevant memories reach the agent without asking it to search; unchanged memori
> L22: - **Hybrid retrieval** — FTS5 BM25 lexical search + sqlite-vec semantic search, merged and re-ranked

## 星数曲线

```mermaid
xychart-beta
    title "kunickiaj/codemem 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-26", "2026-12-02", "2026-12-06"]
    y-axis "stars" 72 --> 85
    line [73, 80, 81, 82, 83, 84, 84]
```

2026-11-06 73 → 2026-12-06 84（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `4efa2e631479` · [字段定义](../../DATASET.md)*
