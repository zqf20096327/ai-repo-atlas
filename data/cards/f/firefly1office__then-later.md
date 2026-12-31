# firefly1office/then-later

⭐ 9 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/firefly1office/then-later) · [官网](https://www.npmjs.com/package/then-later) · 个人维护 · 中文 README

**给 AI 伴侣与长期运行 Agent 提供本机自传体记忆库**

为 AI 角色、AI 伴侣和长期运行的 Agent 设计的 append-only 记忆库：经历以 then 原样保留，后来改的想法以 later 追加而不覆盖，支持按任意过去日期回看（asOf）、可逆封存、想象与经历的隔离；中文字面检索按相邻汉字切词，可选接入本机 embeddings 服务做语义排序。数据存本机明文，不需要 API 密钥，通过 MCP（stdio/本机 HTTP）、CLI 或 JavaScript 库接入。README 自报端到端评测中主动查询较 BM25 取材减少输入但答对率略低，自出考卷上检索表现不高于 BM25。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- then/later/asOf 结构：原文保留、后记追加、按日期回看
- 可逆封存与想象/经历隔离的读取规则
- 中文字面检索无需向量服务，可选本机 embeddings（兼容 /v1/embeddings）做语义排序
- 通过 MCP、CLI、JavaScript 库与本机 HTTP API 接入，数据本机存储

## 适用场景

- 给 AI 伴侣记录经历并保留想法随时间的变化
- 长期运行 Agent 按日期回看截止当时已知的信息
- 在 Claude Desktop/Cursor 等客户端挂载 MCP 记忆工具查询过往对话

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L26: 这是一个**自传体记忆库**，适合 AI 角色、AI 伴侣和长期运行的 Agent。中英文都能检索，数据存在本机，不需要 API 密钥，可以通过 MCP、CLI 或 JavaScript 接入。
> L82: 连接后，在工具列表里找 `memory_read`。宿主可以用 `memory_write` 记下经历，再用 `memory_revise` 给同一条经历追加后记。何时调用由宿主或模型决定，接入后不会自动保存所有聊天。
> L106: 安装 `npm install then-later`。把下面的代码保存为 `story.mjs`，运行 `node story.mjs`。

## 星数曲线

```mermaid
xychart-beta
    title "firefly1office/then-later 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 5 --> 10
    line [6, 8, 9, 9]
```

2026-12-26 6 → 2026-12-31 9（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `96bbd486994c` · [字段定义](../../DATASET.md)*
