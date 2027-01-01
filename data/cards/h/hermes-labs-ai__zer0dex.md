# hermes-labs-ai/zer0dex

⭐ 65 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/hermes-labs-ai/zer0dex) · [官网](https://hermes-labs.ai/zer0dex) · 组织维护

**给本地 AI agent 提供双层长期记忆：Markdown 索引+语义检索**

由 Hermes Labs 开发的本地 agent 记忆工具：用人类可读、可编辑的 Markdown 索引作为 agent 上下文中的知识地图，底层以本地向量库做语义检索，agent host 在模型请求前调用 HTTP /query 决定取回哪些记忆。CLI 可从 Markdown 文件播种记忆、添加文本；默认路径用本地 Ollama 模型做嵌入与记忆抽取，mem0+Chroma 存储，HTTP 服务仅限 loopback 且无鉴权。当前为 0.1.x 开发者预览，需 Python 3.11/3.12 与本机 Ollama；检索结果可能被抽取模型改动，需与源文件核对。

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

- 双层结构：Markdown 索引进上下文，向量库按需检索细节
- 默认走本地 Ollama 模型（嵌入与记忆抽取），存储在本机
- 提供 CLI 与 loopback HTTP API，附 TypeScript host 适配示例
- 附带 86 条记忆、97 案例的评估集（召回率结果自述）

## 适用场景

- 本地长期运行 agent 的笔记超出单个 MEMORY.md 后的记忆管理
- 让 agent 在模型请求前按语义检索取回相关历史记忆
- 检测种子记忆与源文件是否漂移（seed drift check）

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L62: The CLI can seed memories from Markdown, add more text, and query a loopback HTTP server. Your agent host calls `PO
> L68: zer0dex is a fit for developers building a local, long-running agent whose notes have outgrown one `MEMORY.md`, but

## 星数曲线

```mermaid
xychart-beta
    title "hermes-labs-ai/zer0dex 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-10", "2027-01-01"]
    y-axis "stars" 63 --> 66
    line [64, 65, 65]
```

2026-12-02 64 → 2027-01-01 65（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `360f88eec86a` · [字段定义](../../DATASET.md)*
