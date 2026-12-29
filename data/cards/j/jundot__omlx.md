# jundot/omlx

⭐ 26,410 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/jundot/omlx) · [官网](https://omlx.ai) · 个人维护 · 中文 README

**macOS 菜单栏管理的 Apple Silicon LLM 推理服务器**

面向 Apple Silicon Mac 的本地 LLM 推理服务器，支持文本 LLM、VLM、OCR 模型、embedding 与 reranker，提供 OpenAI 兼容 API（/v1）。核心机制包括连续批处理、热内存/冷 SSD 两级 KV 缓存、LRU 驱逐/模型钉住/每模型 TTL 的多模型管理，以及菜单栏 App 和 Web 管理面板。需 macOS 15+、Python 3.11–3.13、Apple Silicon；可通过 Homebrew cask、dmg、Homebrew formula 或源码安装。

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

- 热内存+冷 SSD 两级 KV 缓存，重启后前缀缓存仍可复用
- OpenAI 兼容 API，自动发现 LLM/VLM/embedding/reranker 模型
- 管理面板支持监控、内置聊天、HuggingFace 模型下载与一键集成配置
- 实验性多 Mac 分布式推理与 Prefill 加速（含 NVIDIA GPU Linux 辅助机）

## 适用场景

- 在 Mac 上本地部署多模型推理服务供编码工具调用
- 在菜单栏管理多个模型的加载、钉住与卸载
- 给本地 LLM 配置长上下文缓存以配合编码工作流

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4:  LLM inference, optimized for your Mac Continuous batching and tiered KV caching, managed directly from your menu ba
> L100: The server discovers LLMs, VLMs, embedding models, and rerankers from subdirectories automatically. Any OpenAI-com
> L177: Load LLMs, VLMs, embedding models, and rerankers within the same server. Models are managed through a combination 

## 星数曲线

```mermaid
xychart-beta
    title "jundot/omlx 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 23857 --> 26642
    line [24089, 24121, 24159, 24196, 24271, 24447, 24728, 25043, 25305, 25414, 25516, 25600, 25684, 25774, 25821, 25907, 25956, 25994, 26033, 26098, 26137, 26186, 26236, 26307, 26352, 26410, 26410]
```

2026-11-30 24,089 → 2026-12-29 26,410（+2,321）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `3006128e137a` · [字段定义](../../DATASET.md)*
