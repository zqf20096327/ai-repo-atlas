# karrolcia/hippocampus

⭐ 13 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/karrolcia/hippocampus) · 个人维护

**自托管 MCP 记忆服务器：让 AI 跨平台共享记忆**

自托管的远程 MCP 记忆服务器，通过 Streamable HTTP 暴露 remember/recall/forget 等 11 个记忆工具，任何支持 MCP 的 AI 客户端均可接入。数据模型为知识图谱（实体/观察/关系），语义检索基于本地嵌入模型（首次运行自动下载约 80MB），全库经 SQLCipher 以 AES-256 加密，支持 OAuth 登录。提供 git clone + npm 本地运行，以及 VPS+Caddy、Fly.io、Cloudflare Tunnel 三种服务器部署路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 个 MCP 记忆工具，含 merge/consolidate/export/onboard
- 知识图谱数据模型 + 本地嵌入语义检索
- SQLCipher AES-256 全库加密（含嵌入向量）
- 导出为 CLAUDE.md、markdown、JSON、Obsidian vault 等格式

## 适用场景

- 在 Claude、ChatGPT、Gemini、Cursor 等工具间共享同一份记忆
- 让 AI 记住个人偏好与项目决策并在新会话中召回
- 自托管部署以满足数据隐私与管辖要求（如 EU/GDPR）

## 场景标签

`知识图谱` `语义搜索` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: Hippocampus is an open-source, self-hosted MCP memory server. Deploy it once. Connect it to Claude, ChatGPT, Gemini,
> L29: MCP (Model Context Protocol) is the open standard every major AI platform has adopted. Hippocampus is a remote MCP 
> L31: Data model: knowledge graph with entities, observations, and relationships. Semantic search via local embeddings. E

## 星数曲线

```mermaid
xychart-beta
    title "karrolcia/hippocampus 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-11-30 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f6da46869def` · [字段定义](../../DATASET.md)*
