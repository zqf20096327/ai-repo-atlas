# Gavinbombay/Thaladex

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/Gavinbombay/Thaladex) · [官网](https://huggingface.co/Gavinbombay) · 个人维护

**为本地 AI agent 提供可审计记忆引擎与检索**

单二进制 Rust 记忆引擎（v0.4.0），为 AI agent 提供情节记忆、双时态事实版本、SQLite FTS5 BM25 与向量混合检索（RRF 融合）、多跳 PageRank 图扩展、token 预算上下文编译器及 SHA-256 审计账本。通过 MCP（18 个 stdio 工具）与本地 HTTP API 两种接口暴露，内嵌零 CDN web explorer。加速路径面向 Intel NPU/iGPU 以保持独显 VRAM 完全留给 LLM，后端离线时降级为词法检索。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双时态事实版本（valid_from/valid_until/as_of 查询）与矛盾合并
- BM25+向量 RRF 混合检索、多跳 PPR 图扩展、Stage-2 重排
- SHA-256 哈希链审计账本与写入前密钥脱敏
- 18 个 MCP 工具 + 本地 HTTP API + 零 CDN 内嵌查看器

## 适用场景

- 让 Claude Code、Cursor 等编码 agent 记住项目上下文与历史事实
- 本地 agent 需要检索来源可审计、可验证的场景
- 独显显存紧张时把嵌入与重排放到 NPU/iGPU 上运行
- 需要时点查询与事实冲突自动替代的长期记忆管理

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: ### Local-first, auditable memory engine for AI agents.
> L13: **Thaladex is a portable, single-binary, `#![forbid(unsafe_code)]` Rust memory engine for AI agents (`v0.4.0`) that
> L70: - **Dual MCP + HTTP Surfaces & Embedded Zero-CDN UI**: 18 MCP stdio tools (`search`, `read_page`, `backlinks`, `rec

## 星数曲线

```mermaid
xychart-beta
    title "Gavinbombay/Thaladex 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `588c4b89b694` · [字段定义](../../DATASET.md)*
