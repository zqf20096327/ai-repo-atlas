# jundot/omlx

⭐ 25,305 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/jundot/omlx) · [官网](https://omlx.ai) · 个人维护

**macOS 菜单栏管理的 Apple Silicon 本地 LLM 推理服务器**

运行于 Apple Silicon 的 LLM 推理服务器，提供 OpenAI 兼容 API（localhost:8000/v1），通过 macOS 菜单栏应用或 CLI 管理。核心机制包括连续批处理（基于 mlx-lm BatchGenerator）、热内存+冷 SSD 两级 KV 缓存（含前缀共享与 CoW）、LRU 淘汰/模型钉住/按模型 TTL 的多模型调度。支持文本 LLM、VLM、OCR、embedding 与 reranker 同服务器混部，内置管理面板（监控、聊天、下载、基准测试）。限制：需 macOS 15.0+ 与 M 系列芯片；GLM/MiniMax/Qwen 等家族需编译原生内核否则回退到较慢的通用路径。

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

- 热内存+冷 SSD 两级 KV 缓存，跨请求乃至重启复用前缀缓存
- OpenAI 兼容 API，同服务器混部 LLM/VLM/OCR/embedding/reranker
- LRU 淘汰、模型钉住、按模型 TTL 与进程级内存上限的多模型调度
- 实验性多 Mac 流水线推理与 Prefill 加速器（可搭配 NVIDIA Linux 机器）

## 适用场景

- 在 Mac 上本地运行大模型并接入 Claude Code 等编码工具
- 菜单栏一键管理多个模型的加载、卸载与内存占用
- 为 OpenClaw/Codex/Copilot CLI 等客户端提供本地模型目录
- 用管理面板对模型做 prefill/生成速度基准测试

## 场景标签

`推理引擎` `OCR` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L4:  LLM inference, optimized for your Mac Continuous batching and tiered KV caching, managed directly from your menu ba
> L94: The server discovers LLMs, VLMs, embedding models, and rerankers from subdirectories automatically. Any OpenAI-comp

## 星数曲线

```mermaid
xychart-beta
    title "jundot/omlx 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 23405 --> 25477
    line [23577, 23607, 23636, 23654, 23671, 23699, 23734, 23757, 23767, 23807, 23840, 23884, 23953, 24009, 24040, 24065, 24089, 24121, 24159, 24196, 24271, 24447, 24728, 25043, 25305, 25305]
```

2026-11-12 23,577 → 2026-12-11 25,305（+1,728）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `e595b4b59f84` · [字段定义](../../DATASET.md)*
