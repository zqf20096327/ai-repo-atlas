# jundot/omlx

⭐ 25,821 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/jundot/omlx) · [官网](https://omlx.ai) · 个人维护

**macOS 菜单栏管理的 Apple Silicon 本地 LLM 推理服务器**

面向 Apple Silicon Mac 的本地 LLM 推理服务器，通过 macOS 应用或 CLI 运行，提供 OpenAI 兼容 API（/v1）。核心机制包括持续批处理、热内存+SSD 两级 KV 缓存（前缀共享、重启后可恢复）、多模型同服（LLM/VLM/OCR/嵌入/reranker）与 LRU 驱逐、模型固定与 TTL。内置 Web 管理面板支持监控、聊天、基准测试、HuggingFace 模型下载，可一键配置与 OpenClaw、Codex、Copilot 等客户端的集成。要求 macOS 15+、Python 3.11-3.13。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 100,307 位贡献者
- 涨星:近 1 天 **+30**(自 20261016 起算)
- 安装:pypi 包 `mcp` 月下载 235,193,557
- 平台:MACOS / WEB · 协议:OPENAI-API / MCP

## 能力要点

- 热内存+SSD 两级 KV 缓存，前缀命中可跨请求复用、服务器重启后仍有效
- 持续批处理与多模型同服：LRU 驱逐、模型固定、按模型 TTL、进程内存上限
- OpenAI 兼容 API 与内置管理面板（监控/聊天/基准/模型下载，完全离线运行）
- 实验性多 Mac 流水线推理（Ring/Thunderbolt RDMA），CUDA 辅助机可加速 prefill

## 适用场景

- 在 Mac 菜单栏管理本地模型的加载、驻留与切换
- 为 Claude Code、Codex、Copilot CLI 等编码工具提供本地模型后端
- 用嵌入式 reranker 和 OCR 模型搭建本地检索/文档处理服务
- 把一个大模型切分到多台内存不等的 Mac 上做分布式推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4:  LLM inference, optimized for your Mac Continuous batching and tiered KV caching, managed directly from your menu ba
> L94: The server discovers LLMs, VLMs, embedding models, and rerankers from subdirectories automatically. Any OpenAI-comp
> L115: Supports text LLMs, vision-language models (VLM), OCR models, embeddings, and rerankers on Apple Silicon.

## 星数曲线

```mermaid
xychart-beta
    title "jundot/omlx 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 23487 --> 26033
    line [23699, 23734, 23757, 23767, 23807, 23840, 23884, 23953, 24009, 24040, 24065, 24089, 24121, 24159, 24196, 24271, 24447, 24728, 25043, 25305, 25414, 25516, 25600, 25684, 25774, 25821]
```

2026-11-18 23,699 → 2026-12-17 25,821（+2,122）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `43130e40fd0c` · [字段定义](../../DATASET.md)*
