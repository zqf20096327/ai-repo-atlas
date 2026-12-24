# withabdul/eling

⭐ 75 · Rust · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/withabdul/eling) · 个人维护 · 中文 README

**给 AI 编码代理提供本地长期记忆的 Rust 记忆引擎**

以单个 SQLite 二进制形式为 AI 编码代理与个人助手提供长期记忆：写路径零 LLM 调用，将每轮对话与工具结果按 ISO-8601 时间戳和 SHA-256 哈希原样存入本地 SQLite（WAL）。检索由 FTS5 BM25、本地稠密嵌入（EmbeddingGemma 2，经 Ollama/OpenAI 兼容 API 或可选本地 ONNX）与实体图三路融合（RRF、SQE、grep 兜底）。空闲期后台 worker 做日期锚定、聚类去重、嵌入回填；支持跨代理共享、项目隔离、冲突溯源与永久擦除。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 写路径零 LLM 调用，原样存入本地 SQLite（WAL+FTS5+向量+图）
- BM25/本地嵌入/实体图三路召回，RRF 融合加 grep 字面兜底
- 跨 Antigravity/Codex CLI/Cursor/OpenCode 共享同一记忆
- 按指令永久擦除记忆（含 FTS、向量、图与 AGENTS.md）

## 适用场景

- 让编码代理在多个工具间记住项目规则与偏好
- 在离线/无 API key 环境运行代理记忆（FTS-only 模式）
- 团队按项目空间共享已策展的记忆并防注入

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: > **Local-first, high-recall long-term memory engine for AI coding agents (Antigravity, Codex CLI, Cursor, OpenCode
> L28: 3. **Recall from 3 complementary paths:** Full-text BM25 (`FTS5`), local dense embeddings (`EmbeddingGemma 2` via O
> L98: |**Coding Agent Integration**|Multi-harness CLI + hooks/plugins (Antigravity, Codex, Cursor, OpenCode, Hermes Agent

## 星数曲线

```mermaid
xychart-beta
    title "withabdul/eling 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 67 --> 76
    line [68, 69, 70, 71, 72, 73, 75, 75]
```

2026-12-10 68 → 2026-12-24 75（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `612fb257c681` · [字段定义](../../DATASET.md)*
