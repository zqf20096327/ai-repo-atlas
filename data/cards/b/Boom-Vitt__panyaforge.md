# Boom-Vitt/panyaforge

⭐ 27 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Boom-Vitt/panyaforge) · 个人维护

**本地 AI 记忆库+GraphRAG+MCP 中心：多 AI 工具共享的第二大脑**

以 Rust 单二进制形式运行的本地优先工具，由两大支柱组成：一是跨 Claude Code、Codex、Gemini CLI 等多个 AI 客户端的长期记忆库，内置 Hybrid RAG/GraphRAG 检索与 62 个 MCP 工具，提供 OpenAI 兼容代理 API；二是数据工厂，支持语料清洗、15 种微调范式、HuggingFace 模型下载与 9 种 serving 引擎部署。数据全部留在本地磁盘，无云账号与遥测。从 data-factory 演化而来，保持对 ~/.data-factory 与 factory.py 的向后兼容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨 12 个本地 + 10 个远程 VPS AI 客户端的共享记忆库与 MCP Hub（62 工具/31 资源/19 提示）
- BM25F + 向量 + RRF + 双图 GraphRAG 的混合检索与 OpenAI 兼容 /v1 代理
- 6 轨微调课程 × 15 范式 × 9 后端的本地训练与多平台部署
- 内置 8 标签 3D Studio UI，支持可复现的 8 架构基准对比

## 适用场景

- 让 Claude Code、Codex、Gemini CLI 等工具共享同一份本地长期记忆
- 在本地集中保存与检索所有 AI 对话、文档与代码事实
- 把记忆库语料整理成微调数据并在本地 GPU 上训练部署

## 场景标签

`Agent 记忆` `RAG` `知识图谱` `微调` · 领域:Agent 开发

## 证据(README 行号)

> L10: **PanyaForge** (*ปัญญาฟอร์จ · โรงงานปัญญา*) unites two complete local-first AI pillars inside one compiled Rust bin
> L12: 1. **Universal Local AI Second Brain, Neuro-Hippocampal Hybrid RAG & GraphRAG + Universal MCP Hub** — Capture every
> L13: 2. **End-to-End Local AI Data, Fine-Tuning & Multi-Platform Serving Foundry** — Synthesize your Second Brain into a

## 星数曲线

```mermaid
xychart-beta
    title "Boom-Vitt/panyaforge 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 19 --> 29
    line [20, 28, 27, 27]
```

2026-12-28 20 → 2027-01-01 27（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `47ae54d009e7` · [字段定义](../../DATASET.md)*
