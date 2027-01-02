# jonidimo/sfoltire

⭐ 43 · Rust · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/jonidimo/sfoltire) · [官网](https://jonidimo.github.io/sfoltire/) · 个人维护

**本地 AI 编程会话的离线上下文网关与情景记忆层**

以透明 HTTP 代理形式部署在 AI 应用与本地模型之间（应用→sfoltire:8083→本地 LLM），将长对话轮次折叠归档到 PostgreSQL 17 + pgvector，按需检索回填，避免上下文窗口溢出的 HTTP 400。提供 DBSF 四路融合检索、Truth Ledger 事实核验、全局计数、多上游路由，并原生翻译 Anthropic Messages、OpenAI Responses 协议与 MCP 端点。单行脚本安装，Windows 免 Docker 免管理员，Linux/macOS 提供 Docker Compose 或原生二进制路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 透明 HTTP 网关：兼容 OpenAI Chat/Responses、Anthropic Messages 与 Streamable HTTP MCP 端点
- PostgreSQL 17 + pgvector 存储，DBSF 四路融合检索与情景轮次归档
- Truth Ledger v2.1 事实核验（witness-gated VERIFIED_TRUE、dry_run、fail-closed）
- 100% 离线运行，默认附带 Harrier-OSS-0.6B ONNX 嵌入器

## 适用场景

- 长时间 AI 编程会话中避免上下文长度溢出崩溃
- 让 Claude Code/Codex CLI 等编码代理接入本地模型并压缩上下文
- 在本地硬件上为多个编码代理提供共享的情景记忆库

## 场景标签

`RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: **sfoltire** sits transparently between **Your AI App → `sfoltire (:8083)` → Your Local AI**, paired with a local Po
> L100:         └──► sfoltire :8083  (context gateway · DBSF RAG · EOQ ReFold · Truth Ledger v2.1 · /mcp)
> L68: - **Multi-Upstream, Protocol Translators & Streamable HTTP MCP:** `/u/<alias>/v1`, composable `/p/<slug>/u/<alias>/

## 星数曲线

```mermaid
xychart-beta
    title "jonidimo/sfoltire 星数(近 7 点)"
    x-axis ["2026-12-19", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 0 --> 48
    line [4, 27, 35, 41, 44, 43, 43]
```

2026-12-19 4 → 2027-01-02 43（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5611e6f1f623` · [字段定义](../../DATASET.md)*
