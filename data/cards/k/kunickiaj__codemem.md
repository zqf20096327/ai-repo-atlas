# kunickiaj/codemem

⭐ 87 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/kunickiaj/codemem) · [官网](https://codemem.sh) · 个人维护

**为 OpenCode/Claude Code 等 agent 提供跨会话持久编码记忆**

codemem 为 OpenCode、Claude Code、Codex 和 Pi coding agent 提供跨会话、跨机器的持久化编码记忆：自动捕获决策、死胡同与仓库特定陷阱，并在后续提示中自动注入相关上下文。存储采用本地 SQLite，检索结合 FTS5 BM25 词法搜索与 sqlite-vec 语义搜索后合并重排；支持点对点同步共享项目记忆、内置本地 Web 查看器、OAuth 保护的远程 MCP 端点。限制：要求 Node.js 24.15+，Linux 需设置 ONNXRUNTIME_NODE_INSTALL=skip 跳过 GPU provider 下载，observer 处理使用用户配置的模型提供商可能产生费用，0.53 升级前需备份数据库。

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

- BM25 词法 + sqlite-vec 语义的混合检索并合并重排
- 自动上下文注入：记忆直接进入提示，无需手动搜索
- OpenCode 1/2 双版本插件与 Claude Code 插件支持
- 本地 SQLite 存储，可选点对点同步与团队共享

## 适用场景

- 新会话中让 agent 记起之前任务的决策与原因
- 团队间共享项目编码知识与踩坑记录
- 在多台机器间同步项目记忆

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: codemem is persistent coding memory across sessions, machines, and teammates for OpenCode, Claude Code, Codex, and t
> L14: - **Automatic injection for OpenCode 1 and 2** — the plugin injects context into every prompt, no manual steps; the

## 星数曲线

```mermaid
xychart-beta
    title "kunickiaj/codemem 星数(近 8 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-23", "2026-12-30"]
    y-axis "stars" 82 --> 89
    line [83, 84, 85, 86, 87, 88, 87, 87]
```

2026-12-01 83 → 2026-12-30 87（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `789a3b8733d5` · [字段定义](../../DATASET.md)*
