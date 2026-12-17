# atomicstrata/atomicmemory

⭐ 445 · TypeScript · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/atomicstrata/atomicmemory) · [官网](https://docs.atomicstrata.ai) · 组织维护

**给 AI agent 提供可审计、可纠正的持久语义记忆层**

AtomicMemory 是面向 agent 与 AI 应用的记忆层，包含 Docker 部署的 Core 后端（Postgres/pgvector 存储）、TypeScript SDK、MCP server、Rust CLI `am` 与多个 host 插件。支持记忆的取代、澄清、删除等纠正操作而非仅追加式召回，提取/嵌入/重排等环节以 provider 边界封装保持模型无关。部署可选托管 Hosted Cloud（免 Docker/OpenAI key）或本地运行 Core（需 Docker 与 OpenAI key）。CLI 安装包带 SHA256 校验与可选构建来源证明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Correction-aware 记忆模型：支持 supersede/clarify/delete 而非仅追加
- Core 本地运行可审计变更与检索路径，或使用托管 Cloud
- 通过 MCP server 接入 cursor/claude-code/codex/opencode 等 host
- 提供 vercel-ai/openai-agents/langchain/langgraph/mastra 五个框架适配器

## 适用场景

- 为跨会话的 agent 保存并检索用户偏好与事实
- 接入 Cursor、Claude Code 等 host 的 MCP 记忆服务
- 用 TypeScript SDK 在服务端集成记忆读写

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: **Inspectable, correction-aware memory for agents and AI applications.**
> L92: - **Portable** — use one memory protocol through the CLI, MCP server, SDK,
> L168: Both initialization paths leave an active profile that the published MCP server

## 星数曲线

```mermaid
xychart-beta
    title "atomicstrata/atomicmemory 星数(近 15 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 438 --> 446
    line [440, 441, 440, 441, 439, 440, 439, 440, 441, 442, 444, 445, 444, 445, 445]
```

2026-11-18 440 → 2026-12-17 445（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `a3a32e513bef` · [字段定义](../../DATASET.md)*
