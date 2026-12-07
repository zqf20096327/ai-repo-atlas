# janbjorge/rekal

⭐ 52 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/janbjorge/rekal) · [官网](https://janbjorge.github.io/rekal/) · 个人维护

**给 AI 编码 agent 提供本地长期记忆的 MCP 服务器**

rekal 是一个 MCP 服务器，在 agent 工作过程中存储持久化事实（用户偏好、项目决策、检索所得结论），并在后续会话中按当前任务召回。全部数据存于单个本地 SQLite 文件，嵌入由 fastembed 在本地计算，无需云服务或 API key。召回采用 BM25 关键词、向量相似度与时间衰减的混合评分，可配置权重。附 CLI 用于查询、导出、清理；为 Claude Code 提供 hook 插件实现自动注入与保存，其他 MCP 客户端需手动配置调用。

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

- 混合检索：BM25 关键词 + 向量相似度 + 时间衰减单一评分
- 本地计算嵌入（BAAI/bge-small-en-v1.5，ONNX），无云服务与 API key
- 全部数据存于单个 SQLite 文件，无需数据库服务器或独立向量库
- 三个 MCP 工具 + CLI 管理命令，Claude Code 提供 hook 插件

## 适用场景

- 让编码 agent 在多个会话间记住我的偏好与项目决策
- 本地存储 agent 记忆，避免依赖云服务
- 按项目作用域隔离和管理 agent 记忆数据

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: rekal is an MCP server. As your agent works, it stores durable facts in rekal, such as your preferences, decisions 
> L24: - Each recall blends BM25 keyword match, vector similarity, and recency into one score, so exact identifiers and pa
> L26: - Any MCP client works, including Claude Code, Codex CLI, OpenCode, and Cursor.

## 星数曲线

```mermaid
xychart-beta
    title "janbjorge/rekal 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-07"]
    y-axis "stars" 51 --> 54
    line [53, 52, 52]
```

2026-11-07 53 → 2026-12-07 52（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `359054f43420` · [字段定义](../../DATASET.md)*
