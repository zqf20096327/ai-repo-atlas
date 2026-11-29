# kunickiaj/codemem

⭐ 83 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/kunickiaj/codemem) · [官网](https://codemem.sh) · 个人维护

**为 OpenCode/Claude Code 等 agent 提供跨会话持久编码记忆的工具**

codemem 为 OpenCode、Claude Code、Codex、Pi 等 agent 提供跨会话、跨机器、跨队友的持久编码记忆：捕获决策、死路与仓库特有陷阱，并在后续提示中自动注入相关上下文。检索采用 FTS5 BM25 词法与 sqlite-vec 语义搜索混合重排；存储为本机 SQLite，可选 P2P 同步与共享。通过插件接入宿主（npx 配置）并提供 MCP 端点、本地 Web viewer。限制：语义嵌入依赖 ONNX Runtime CPU 推理，observer 处理会将上下文发送到所配置模型，可能产生费用。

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

- 混合检索：FTS5 BM25 + sqlite-vec 语义搜索合并重排
- 本地 SQLite 存储，支持 P2P 同步与队友共享
- OpenCode/Claude Code/Codex/Pi 共享同一项目记忆库
- OAuth 保护的远程 Streamable HTTP MCP 端点

## 适用场景

- 让新会话自动回顾上次任务中做过的决策
- 在多台机器间同步项目编码知识
- 团队成员之间共享仓库特有的坑与修复经验

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17: codemem is persistent coding memory across sessions, machines, and teammates for OpenCode, Claude Code, Codex, and 
> L19: - **Automatic context injection** — relevant memories reach the agent without asking it to search; unchanged memori
> L22: - **Hybrid retrieval** — FTS5 BM25 lexical search + sqlite-vec semantic search, merged and re-ranked

## 星数曲线

```mermaid
xychart-beta
    title "kunickiaj/codemem 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-26", "2026-11-29"]
    y-axis "stars" 72 --> 84
    line [73, 78, 73, 80, 81, 82, 83, 83]
```

2026-10-27 73 → 2026-11-29 83（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `61d2118abda8` · [字段定义](../../DATASET.md)*
