# wandercom/kindex

⭐ 54 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/wandercom/kindex) · [官网](https://wandercom.github.io/kindex/) · 组织维护

**供多个编码 agent 共享读写的本地知识图谱**

以本地 SQLite 知识图谱为核心的 CLI 与 MCP 服务器，供 Claude Code、Codex、Gemini CLI、Cursor 等 MCP agent 共同读写：跨会话与重启的记忆连续性、跨厂商交接、多 agent 并行时的协调。机制上采用带类型节点、来源与衰减的加权知识图谱，按 token 预算注入上下文，含后台 Dream 去重合并与 v11→v12 schema 迁移回滚流程。图数据存于 ~/.kindex/ 与仓库 .kin/，默认不上传数据；公司级 Kinbase 产品另在开发中。要求 Python 3.10+，以 BSL 1.1 许可发布。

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

- MCP 服务器暴露 88 个工具（search/context/learn/graph_merge/dream 等）
- 为 Claude Code/Codex/Gemini CLI/Antigravity/Muse 提供 setup 命令写入各自配置
- 图数据全本地 SQLite（~/.kindex/ 与 .kin/），默认不外发
- Dream 后台合并与事务安全的 schema 迁移快照回滚

## 适用场景

- 在 Claude Code 与 Codex 之间交接上下文与已定决策
- 多个 agent 并行开发时共享约束与协调状态
- 为个人与代码库维护带来源的长期知识图谱

## 场景标签

`知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: Claude Code, Codex, Gemini CLI, Google Antigravity, OpenCode, Cursor, Grok Build, and other MCP-capable agents each
> L17: > **Memory plugins capture what happened. Kindex captures what it means and how it connects.** Most memory tools ar
> L159: The full MCP server exposes 88 tools, including `search`, `add`, `context`, `show`, `ask`, `learn`, `link`, `edit`

## 星数曲线

```mermaid
xychart-beta
    title "wandercom/kindex 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-30", "2027-01-01"]
    y-axis "stars" 52 --> 55
    line [53, 54, 54]
```

2026-12-03 53 → 2027-01-01 54（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `9d5c9afbc220` · [字段定义](../../DATASET.md)*
