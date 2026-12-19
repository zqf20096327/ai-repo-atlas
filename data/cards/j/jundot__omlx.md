# jundot/omlx

⭐ 25,994 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/jundot/omlx) · [官网](https://omlx.ai) · 个人维护 · 中文 README

**给 Mac 用户的菜单栏管理 LLM 本地推理服务器**

运行于 Apple Silicon 的本地 LLM 推理服务器，通过 macOS 菜单栏应用或 CLI 管理。提供连续批处理、热内存/SSD 两级 KV 缓存、多模型共驻（LRU 驱逐、固定、TTL）、/v1 OpenAI 兼容 API、Web 管理面板（监控、内置聊天、基准测试、HuggingFace 模型下载）。支持文本 LLM、VLM、OCR、嵌入与重排模型；实验性支持多 Mac 流水线分布式推理。安装方式为 DMG 安装包、Homebrew 或源码构建，需 macOS 15+、Python 3.11-3.13。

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

- 热内存 + SSD 两级 KV 缓存，跨请求与重启可复用
- OpenAI 兼容 API（http://localhost:8000/v1）与 Web 管理面板
- 同一服务器共载 LLM、VLM、嵌入与重排模型，支持固定/TTL/LRU 管理
- 实验性多 Mac 流水线推理与 Prefill 加速器（helper 可为 NVIDIA Linux 机器）

## 适用场景

- 在 Mac 上本地运行开源模型供编码工具（如 Claude Code）调用
- 用菜单栏/面板管理多个本地模型的加载与卸载
- 为 VLM/OCR/嵌入/重排任务搭建统一的本地推理入口
- 用两台 Mac 组合运行超出单机内存的模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4:  LLM inference, optimized for your Mac Continuous batching and tiered KV caching, managed directly from your menu ba
> L94: The server discovers LLMs, VLMs, embedding models, and rerankers from subdirectories automatically. Any OpenAI-comp

## 星数曲线

```mermaid
xychart-beta
    title "jundot/omlx 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 23538 --> 26175
    line [23757, 23767, 23807, 23840, 23884, 23953, 24009, 24040, 24065, 24089, 24121, 24159, 24196, 24271, 24447, 24728, 25043, 25305, 25414, 25516, 25600, 25684, 25774, 25821, 25907, 25956]
```

2026-11-20 23,757 → 2026-12-19 25,956（+2,199）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `1c2c528b59d2` · [字段定义](../../DATASET.md)*
