# FusionBitSoft/latch

⭐ 3 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/FusionBitSoft/latch) · [官网](https://github.com/FusionBitSoft/latch/releases/latest) · 组织维护

**本地 AI 代理与可编辑记忆层：给 Ollama 等后端注入事实记忆**

以 Go 编写的本地 AI 服务器，作为 OpenAI 兼容 `/v1` 代理运行：拦截提示词，从 `SparseMem` 检索已验证事实（E₈ Voronoi + BM25 + RRF）注入上下文，写/改/删事实零额外 LLM 调用，附 LoopDetector 检测推理循环、Paperless-ngx OCR 摄取、MCP stdio 服务器与 Prometheus 指标。面向本地 LLM 用户、自托管 homelab 与小型事务所。可纯 CPU 内置引擎运行，或置于 Ollama/llama.cpp/LM Studio/vLLM 等后端之前；内置 embedder 仅支持词汇级精确召回，语义匹配需外接 dense embedder。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1 步可编辑事实记忆 SparseMem（增/改/删 0 次 LLM 调用，双时态审计字段）
- 通用 OpenAI /v1 代理，前置 Ollama/llama.cpp/LM Studio/vLLM 并保留前缀缓存
- Directional-RLS LoopDetector 捕获 A→A 与 A→B→A→B 推理循环
- 零依赖 MCP stdio 服务器，暴露 sparsemem_search/add/edit/delete 等工具

## 适用场景

- 给本地 Ollama/llama.cpp 模型加一层即时可编辑的事实记忆
- 为 AI Agent 提供保留 IP、commit SHA 等原文的持久记忆并拦截推理循环
- 从 Paperless-ngx 拉取 OCR 文档构建本地可审计知识库
- 在 Proxmox LXC 中以 <20MB RAM sidecar 与自托管服务共存

## 场景标签

`RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: *by FusionBitSoft — zero-CGo local AI server with 1-step editable memory (`SparseMem`), a Directional-RLS reasoning 
> L27:  - Sits in front of **Ollama**, **llama.cpp**, **LM Studio**, **vLLM**, or cloud APIs (`/v1/models`, `/v1/chat/comp
> L117: Connect Claude, Hermes, Cursor, or any MCP-compatible client to your live `SparseMem`:

## 星数曲线

```mermaid
xychart-beta
    title "FusionBitSoft/latch 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2e46de32283b` · [字段定义](../../DATASET.md)*
