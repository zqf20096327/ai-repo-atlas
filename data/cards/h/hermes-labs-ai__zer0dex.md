# hermes-labs-ai/zer0dex

⭐ 65 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/hermes-labs-ai/zer0dex) · [官网](https://hermes-labs.ai/zer0dex) · 组织维护

**为 AI agent 提供双层本地记忆：Markdown 索引+语义检索**

zer0dex 为本地长期运行的 agent 提供记忆基础设施：一层是可读可编辑的 Markdown 索引，置于 agent 上下文中；另一层是本地向量存储，agent 宿主在模型请求前调用 POST /query 语义检索细节。CLI 支持从 Markdown 种子记忆、添加文本、查询 loopback HTTP 服务；默认路径用本地 Ollama 模型做嵌入与抽取，mem0 与 Chroma 存储。产品不自动挂接 agent，需宿主自行集成（附 TypeScript 适配器示例）。当前为 0.1.x 开发者预览版，非托管团队服务。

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

- 双层结构：可读 Markdown 索引 + 本地向量存储语义检索
- 默认全程本地：Ollama 嵌入/抽取，mem0 与 Chroma 存储
- 提供 CLI 与 loopback HTTP API（POST /query），附 TypeScript 宿主适配器
- 附种子漂移检查脚本与 86 记忆/97 案例的评估数据

## 适用场景

- 为笔记超出单个 MEMORY.md 的本地 agent 建立可读长期记忆
- 在模型请求前按需检索相关记忆，避免全量注入上下文
- 校验源文件与已种子记忆是否漂移

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L60: The CLI can seed memories from Markdown, add more text, and query a loopback HTTP server. Your agent host calls `PO
> L62: The default path uses local Ollama models for embeddings and memory extraction, with mem0 and Chroma for storage. Y
> L66: zer0dex is a fit for developers building a local, long-running agent whose notes have outgrown one `MEMORY.md`, but

## 星数曲线

```mermaid
xychart-beta
    title "hermes-labs-ai/zer0dex 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-12-10", "2026-12-18"]
    y-axis "stars" 63 --> 66
    line [64, 65, 65]
```

2026-11-19 64 → 2026-12-18 65（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3a96ab73f345` · [字段定义](../../DATASET.md)*
