# hermes-labs-ai/zer0dex

⭐ 65 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/hermes-labs-ai/zer0dex) · [官网](https://hermes-labs.ai/zer0dex) · 组织维护

**给 AI agent 的本地双层记忆：Markdown 索引+语义检索**

为长期运行的 agent 提供本地记忆组件：一个人类可读可编辑的 Markdown 索引（放入 agent 上下文），配合本地向量存储按语义检索细节。CLI 可从 Markdown 播种记忆、追加文本、查询本地 HTTP 服务；agent 宿主在模型请求前调用 POST /query 并决定纳入哪些匹配。默认嵌入与抽取用本地 Ollama 模型，存储用 mem0 与 Chroma。需 Python 3.11/3.12 与 Ollama；处于 0.1.x 开发者预览阶段，非托管团队服务或完整 agent 框架。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 双层结构：可读可编辑的 Markdown 索引 + 本地向量记忆存储
- 提供 CLI 与回环 HTTP 服务（POST /query），由 agent 宿主决定何时查询
- 默认路径使用本地 Ollama 嵌入与抽取模型，存储用 mem0 与 Chroma
- 内置 86 条记忆、97 例的评测集，平均召回 91.2%

## 适用场景

- 为本地长期运行的 agent 添加超出单个 MEMORY.md 的长期记忆
- 保持 agent 记忆可人工审阅与编辑
- 在本地机器上保存检索存储而不上传数据

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L37: The CLI can seed memories from Markdown, add more text, and query a loopback HTTP server. Your agent host calls `PO
> L43: zer0dex is a fit for developers building a local, long-running agent whose notes have outgrown one `MEMORY.md`, but

## 星数曲线

```mermaid
xychart-beta
    title "hermes-labs-ai/zer0dex 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-12-10", "2026-12-11"]
    y-axis "stars" 63 --> 66
    line [64, 65, 65]
```

2026-11-12 64 → 2026-12-11 65（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `83c8e2d9f9f4` · [字段定义](../../DATASET.md)*
