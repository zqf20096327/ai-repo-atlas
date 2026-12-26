# kunickiaj/codemem

⭐ 87 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/kunickiaj/codemem) · [官网](https://codemem.sh) · 个人维护

**为 AI 编码代理提供跨会话持久化记忆的插件工具**

codemem 为 OpenCode、Claude Code、Codex、Pi 等编码代理提供跨会话、跨机器的持久化记忆：自动捕获决策、死路与仓库相关陷阱，并在后续提示中自动注入相关上下文。存储本地 SQLite，检索采用 FTS5 BM25 词法与 sqlite-vec 语义混合重排；支持 P2P 同步共享、本地 Web 查看器、MCP 远程访问与自动纠错。需要 Node.js 24.15+；观察者处理走用户配置的模型，可能产生费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自动上下文注入，无需手动搜索即可让代理获得相关记忆
- FTS5 BM25 + sqlite-vec 语义的混合检索与重排
- 本地 SQLite 存储，支持 P2P 同步与团队成员共享
- OpenCode/Claude Code/Codex/Pi 多代理共享同一项目级存储

## 适用场景

- 让编码代理在新会话中记住此前的架构决策与踩坑记录
- 在多台机器或团队成员之间同步项目记忆
- 通过本地 Web UI 浏览会话、记忆与观察者输出

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: codemem is persistent coding memory across sessions, machines, and teammates for OpenCode, Claude Code, Codex, and t
> L10: - **Automatic context injection** — relevant memories reach the agent without asking it to search; unchanged memori
> L14: - **Automatic injection for OpenCode 1 and 2** — the plugin injects context into every prompt, no manual steps; the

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `50b0c708088f` · [字段定义](../../DATASET.md)*
