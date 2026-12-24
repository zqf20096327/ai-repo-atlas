# wandercom/kindex

⭐ 53 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/wandercom/kindex) · [官网](https://wandercom.github.io/kindex/) · 组织维护

**给 MCP 编码 agent 提供跨工具共享的本地知识图谱记忆**

本地知识图谱型记忆索引：Claude Code、Codex、Gemini CLI、Cursor 等 MCP agent 各自记忆互不相通，Kindex 作为它们共同读写的图存储，提供带类型的节点、来源追溯与衰减机制，按 token 预算管理注入的上下文量。以 MCP 插件或独立 CLI（kin/kin-mcp）分发，图数据为本地 SQLite（~/.kindex/ 与仓库 .kin/），完整 MCP 服务器暴露 87 个工具，覆盖搜索、上下文注入、图合并、任务协调与锁定。同引擎的公司版 Kinbase 尚在开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多 agent 共享读写的本地知识图谱（SQLite 存储，数据不出本机）
- 带类型节点、来源追溯与衰减的加权图，按 token 预算控制上下文注入
- 完整 MCP 服务器暴露 87 个工具（search/ask/learn/dream/graph_merge 等）
- 提供 Claude Code 插件及 Codex/Gemini/Antigravity/Muse 的一键 MCP 配置命令

## 适用场景

- 多个编码 agent 之间延续会话记忆与交接决策
- 团队内沉淀工程约束与标准供每次编码会话使用
- 多个 agent 并行工作时的实时协调与锁定

## 场景标签

`知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: Claude Code, Codex, Gemini CLI, Google Antigravity, OpenCode, Cursor, and other MCP-capable agents each remember fo
> L159: The full MCP server exposes 87 tools, including `search`, `add`, `context`, `show`, `ask`, `learn`, `link`, `edit`

## 星数曲线

```mermaid
xychart-beta
    title "wandercom/kindex 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-24"]
    y-axis "stars" 51 --> 54
    line [52, 53, 53]
```

2026-11-25 52 → 2026-12-24 53（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4444953cb9fd` · [字段定义](../../DATASET.md)*
