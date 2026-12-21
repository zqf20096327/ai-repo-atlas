# AncientiCe/palace-rs

⭐ 19 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/AncientiCe/palace-rs) · [官网](https://palacememory.com/) · 个人维护

**给编码 agent 提供本地跨会话记忆的 MCP 服务器**

用 Rust 编写的 MCP 服务器，为 Claude Code、Codex、Cursor 等编码 agent 提供跨会话记忆：逐字存储代码、笔记与会话记录，在会话开始、提交 prompt 等时机通过 hooks 自动注入相关记忆，检索采用 BM25 与本地嵌入余弦相似度融合，每条结果附带来源出处。数据存于单个 SQLite 文件，嵌入在本地 CPU 上用 ONNX Runtime 运行，无需 API key；另提供 Palace Server 供团队共享自托管记忆（60 天试用）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制 + 单 SQLite 文件，无 API key、无云端依赖
- 本地嵌入（all-MiniLM-L6-v2，ONNX Runtime/CPU）与 BM25 混合检索
- hooks 在会话启动、prompt 提交等时机自动召回记忆
- 支持多嵌入模型迁移并带 recall@5/延迟验证与回滚

## 适用场景

- 让编码 agent 记住项目决策与修复历史，避免每个会话重复说明
- 在多个 agent 客户端之间共享同一份项目记忆
- 为虚构设定、教练笔记等非代码场景保留长期记录

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13:  Local-first memory for coding agents.
> L27: Palace gives Claude Code, Codex, Cursor, Gemini CLI, VS Code, OpenCode,
> L62: - **Shipping as one binary.** No Python, no vector database, no Docker. One

## 星数曲线

```mermaid
xychart-beta
    title "AncientiCe/palace-rs 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-21"]
    y-axis "stars" 11 --> 20
    line [12, 14, 16, 18, 19, 19]
```

2026-11-22 12 → 2026-12-21 19（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `986bcfaeb2e9` · [字段定义](../../DATASET.md)*
