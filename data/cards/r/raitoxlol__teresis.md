# raitoxlol/teresis

⭐ 11 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/raitoxlol/teresis) · [官网](https://www.raitox.tech/teresis) · 个人维护

**给 AI agent 提供共享本地长期记忆的 MCP 服务器**

Teresis 将多个 AI agent（Claude Code、Codex、Cursor、Hermes 等）的记忆集中到本机单个 SQLite 文件中，写入路径零 LLM 调用，开箱无需 API key 或云端账户。核心机制包括命名核心记忆块、基于 key 的可更新记忆槽与完整历史时间线、作用域隔离（global/user/project 路径）、FTS5 BM25 + trigram 模糊 + 可选嵌入的三通道检索、密钥脱敏规则，以及本地浏览器 Memory Studio。安装走 Homebrew 或 uvx 从 GitHub 运行；语义检索可通过 TERESIS_EMBED 指向 Ollama 或 OpenAI 兼容服务器。README 含大量自建基准与竞品对比表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 SQLite 文件被多个 agent 共享，写入零 LLM 调用
- key 更新槽 + history/as_of 时间线，自动去重与取代
- FTS5 BM25、trigram 模糊、可选嵌入三通道检索与 MMR 可选多样化
- 写时密钥脱敏、作用域隔离、WAL 并发写入

## 适用场景

- 让 Claude Code、Codex、Cursor 等多个 agent 共享同一份本地记忆
- 项目配置、偏好、约定等事实变更后自动更新并保留历史
- 本地离线环境下为 agent 提供长期记忆而无需云端服务

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: *τήρησις* ("faithful keeping") — shared local memory for your AI agents. Tell Claude Code, Codex,
> L5: keeps it safely on your machine in one SQLite file.
> L10: search for paraphrased questions? Point `TERESIS_EMBED` at Ollama or any OpenAI-compatible server

## 星数曲线

```mermaid
xychart-beta
    title "raitoxlol/teresis 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-22", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 12
    line [3, 9, 10, 11, 11]
```

2026-12-09 3 → 2027-01-02 11（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `07bf9d71d835` · [字段定义](../../DATASET.md)*
