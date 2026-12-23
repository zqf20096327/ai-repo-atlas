# jundot/omlx

⭐ 26,137 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/jundot/omlx) · [官网](https://omlx.ai) · 个人维护 · 中文 README

**macOS 菜单栏管理的 Apple Silicon 本地 LLM 推理服务器**

面向 Apple Silicon Mac 的本地 LLM 推理服务器，支持文本 LLM、VLM、OCR、embedding 与 reranker，暴露 OpenAI 兼容 API（localhost:8000/v1），并附内置聊天 UI 与管理面板。核心机制：连续批处理（基于 mlx-lm BatchGenerator）、热内存+冷 SSD 两级 KV 缓存（前缀共享、重启后可恢复）、多模型共载与 LRU 驱逐/固定/TTL 管理。提供 DMG 安装包（含自动更新与 CLI shim）、Homebrew 及源码安装；要求 macOS 15+、Python 3.11–3.13、M1–M5 芯片。源码构建支持跨 Mac 流水线分布式推理（实验性）。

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

- OpenAI 兼容 API + 管理面板 Web UI（8 种界面语言，离线可用）
- 热 RAM + 冷 SSD 两级 KV 缓存，前缀缓存跨请求/重启复用
- 多模型共载：LRU 驱逐、模型固定、按模型 TTL、总内存上限
- 一键集成 OpenClaw/Codex/Copilot CLI 等客户端，含模型目录注入

## 适用场景

- 在 Mac 上本地托管 LLM 供编码工具（如 Claude Code）调用
- 菜单栏管理多个本地模型的加载、卸载与切换
- 同一服务器同时服务 LLM、VLM、embedding 与 reranker
- 多台 unequal-memory Mac 间拆分大模型做分布式推理（实验性）

## 场景标签

`OCR` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L4:  LLM inference, optimized for your Mac Continuous batching and tiered KV caching, managed directly from your menu ba
> L94: The server discovers LLMs, VLMs, embedding models, and rerankers from subdirectories automatically. Any OpenAI-comp
> L57: Requires macOS 15.0+ (Sequoia), Python 3.11–3.13, and Apple Silicon (M1/M2/M3/M4/M5).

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `bd6391f53f1a` · [字段定义](../../DATASET.md)*
