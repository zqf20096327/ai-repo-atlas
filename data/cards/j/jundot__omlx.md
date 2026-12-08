# jundot/omlx

⭐ 24,728 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/jundot/omlx) · [官网](https://omlx.ai) · 个人维护 · 中文 README

**macOS 菜单栏管理的 Apple Silicon 本地 LLM 推理服务器**

面向 Apple Silicon Mac 的本地 LLM 推理服务器，通过 mlx-lm 的 BatchGenerator 支持连续批处理，KV 缓存分为内存热层与 SSD 冷层并在重启后可复用。可在同一服务器混载 LLM、VLM、OCR、嵌入与重排模型，提供 LRU 驱逐、模型固定、按模型 TTL 等内存管理；通过 /v1 暴露 OpenAI 兼容 API，内置管理面板、聊天界面、HuggingFace 模型下载与一键客户端集成。要求 macOS 15+、Python 3.11–3.13、M 系列芯片；源码安装编译原生内核需完整 Xcode。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 100,307 位贡献者
- 涨星:近 1 天 **+30**(自 20261016 起算)
- 安装:pypi 包 `mcp` 月下载 235,193,557
- 平台:MACOS / WEB · 协议:OPENAI-API / MCP

## 能力要点

- 连续批处理 + 热/SSD 两级 KV 缓存，重启后缓存可复用
- 单服务器混载 LLM/VLM/OCR/嵌入/重排模型，LRU 驱逐与 TTL 管理
- OpenAI 兼容 API 与 /admin 管理、聊天、基准测试面板
- 实验性多 Mac 流水线推理与 Prefill 加速器

## 适用场景

- 在 Mac 菜单栏一键启停本地模型服务器
- 给 Claude Code、Codex 等本地工具提供 OpenAI 兼容端点
- 长上下文编码场景下复用前缀缓存减少重算
- 在同一服务中切换文本、视觉与嵌入模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4:  LLM inference, optimized for your Mac Continuous batching and tiered KV caching, managed directly from your menu ba
> L94: The server discovers LLMs, VLMs, embedding models, and rerankers from subdirectories automatically. Any OpenAI-comp
> L115: Supports text LLMs, vision-language models (VLM), OCR models, embeddings, and rerankers on Apple Silicon.

## 星数曲线

```mermaid
xychart-beta
    title "jundot/omlx 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 23335 --> 24854
    line [23461, 23511, 23536, 23577, 23607, 23636, 23654, 23671, 23699, 23734, 23757, 23767, 23807, 23840, 23884, 23953, 24009, 24040, 24065, 24089, 24121, 24159, 24196, 24271, 24447, 24728, 24728]
```

2026-11-08 23,461 → 2026-12-08 24,728（+1,267）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `0e9e45536424` · [字段定义](../../DATASET.md)*
