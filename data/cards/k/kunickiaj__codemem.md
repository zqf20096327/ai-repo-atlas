# kunickiaj/codemem

⭐ 87 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/kunickiaj/codemem) · [官网](https://codemem.sh) · 个人维护

**为 OpenCode/Claude Code 等 AI 编码代理提供跨会话持久记忆**

codemem 是面向 OpenCode、Claude Code、Codex、Pi 编码代理的持久化编码记忆工具：自动捕获会话中的决策、失败路径与仓库特有陷阱，存入本机 SQLite，后续提示时通过 FTS5 BM25 词法检索与 sqlite-vec 语义检索混合召回并自动注入上下文。以 OpenCode 插件与 Claude Code 插件形式集成，多代理共享同一项目级存储；支持 P2P 同步在机器与队友间共享项目记忆，内置本地 Web 查看器浏览记忆与会话。observer 处理使用用户配置的模型 provider，可能产生费用。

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

- BM25 + sqlite-vec 语义检索混合召回并自动注入提示
- OpenCode 1/2 与 Claude Code 插件集成，多代理共享一个项目存储
- P2P 同步跨机器与队友共享项目记忆
- 本地 SQLite 存储，附带本地 Web 查看器

## 适用场景

- 让编码代理在新会话中回忆此前项目的决策与原因
- 团队间共享某个仓库的编码知识与陷阱记录
- 在多台机器间同步项目级 AI 编码记忆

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
    x-axis ["2026-11-28", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-23", "2026-12-27"]
    y-axis "stars" 82 --> 89
    line [83, 84, 85, 86, 87, 88, 87, 87]
```

2026-11-28 83 → 2026-12-27 87（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `61ff6b0a26c1` · [字段定义](../../DATASET.md)*
