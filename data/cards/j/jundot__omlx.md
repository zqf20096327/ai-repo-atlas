# jundot/omlx

⭐ 26,236 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/jundot/omlx) · [官网](https://omlx.ai) · 个人维护

**给 Mac 用户的 Apple Silicon 本地 LLM 推理服务器，菜单栏管理**

面向 Apple Silicon 的本地 LLM 推理服务器：在同一服务内加载文本 LLM、VLM、OCR、embedding 与 reranker 模型，提供 OpenAI 兼容 API（/v1）与管理 Web 界面。核心机制包括连续批处理、热内存+冷 SSD 两级 KV 缓存（前缀共享、重启后可复用）、LRU 驱逐/置顶/TTL 等多模型内存管理，以及实验性的多 Mac 流水线推理。需 macOS 15+ 与 Apple Silicon（M1–M5），Python 3.11–3.13。提供 macOS App、Homebrew 与源码三种安装方式，内置 HuggingFace 模型下载器与多语言管理面板。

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

- 连续批处理与热内存+冷 SSD 两级 KV 缓存，缓存可跨请求与重启复用
- 同一服务器内混合加载 LLM/VLM/OCR/embedding/reranker，支持 LRU 驱逐、置顶与按模型 TTL
- 菜单栏 macOS App 与 Web 管理面板（聊天、监控、基准测试、一键集成配置）
- 实验性多 Mac 分布式推理与 Prefill 加速器（可借调 Linux+NVIDIA 机器做 prefill）

## 适用场景

- 在 Mac 上本地运行多模型推理服务，供 OpenAI 兼容客户端调用
- 配合 Claude Code 等编码工具做本地长上下文编码任务
- 多台 unequal-memory Mac 之间拆分大模型做分布式推理
- 用菜单栏/管理面板统一管理本地模型的加载、下载与内存占用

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
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 23725 --> 26464
    line [23953, 24009, 24040, 24065, 24089, 24121, 24159, 24196, 24271, 24447, 24728, 25043, 25305, 25414, 25516, 25600, 25684, 25774, 25821, 25907, 25956, 25994, 26033, 26098, 26137, 26186, 26236]
```

2026-11-26 23,953 → 2026-12-25 26,236（+2,283）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f9be341b0287` · [字段定义](../../DATASET.md)*
