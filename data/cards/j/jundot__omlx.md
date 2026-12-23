# jundot/omlx

⭐ 26,137 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/jundot/omlx) · [官网](https://omlx.ai) · 个人维护

**面向 Mac 用户的菜单栏本地 LLM 推理服务器**

运行在 Apple Silicon 上的本地推理服务器，通过 macOS 菜单栏应用管理：支持文本 LLM、VLM、OCR、embedding 与 reranker 同机共载，提供连续批处理与热内存+冷 SSD 两级 KV 缓存（重启后可复用）。服务器自动发现模型目录，暴露 OpenAI 兼容接口，内置 Web 管理面板、聊天 UI、HuggingFace 模型下载器，并可一键接入多款编码 Agent CLI。要求 macOS 15+、Python 3.11–3.13。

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

- 两级 KV 缓存：内存热层 + SSD 冷层（safetensors），跨请求/重启复用
- 连续批处理与多模型共载：LRU 驱逐、手动加载/卸载、模型钉住与按模型 TTL
- OpenAI 兼容 API（/v1），内置 /admin 监控、聊天、基准测试面板
- 实验性多 Mac 流水线推理与 Prefill 加速器（可搭配 Linux+GPU 助手机）

## 适用场景

- 在 Mac 菜单栏一键管理本地模型的加载、切换与下载
- 为本地编码工具提供 OpenAI 兼容 API 后端
- 多 Mac 场景下拆分或加速超大模型的推理
- 本地同时运行 LLM、VLM、OCR、embedding 等多类模型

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
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 23611 --> 26366
    line [23840, 23884, 23953, 24009, 24040, 24065, 24089, 24121, 24159, 24196, 24271, 24447, 24728, 25043, 25305, 25414, 25516, 25600, 25684, 25774, 25821, 25907, 25956, 25994, 26033, 26098, 26137]
```

2026-11-24 23,840 → 2026-12-23 26,137（+2,297）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f41fbb85dd73` · [字段定义](../../DATASET.md)*
