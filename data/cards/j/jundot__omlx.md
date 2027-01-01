# jundot/omlx

⭐ 26,650 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/jundot/omlx) · [官网](https://omlx.ai) · 个人维护 · 中文 README

**macOS 菜单栏管理的 Apple Silicon 本地 LLM 推理服务器**

面向 Apple Silicon Mac 的本地 LLM 推理服务器，通过 macOS 应用（菜单栏）或 CLI/Homebrew 服务运行。核心机制包括连续批处理、热内存+SSD 两级 KV 缓存（前缀共享、重启后可恢复）、多模型共载（LLM/VLM/嵌入/重排）与 LRU 驱逐、内存上限控制。对外暴露 OpenAI 兼容 API（localhost:8000/v1），内置 Web 管理面板与聊天界面，支持从 HuggingFace 搜索下载模型，可一键配置多个编码工具接入。要求 macOS 15+、Python 3.11–3.13、Apple Silicon。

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

- 热内存+SSD 两级 KV 缓存，前缀跨请求复用且重启后仍可恢复
- OpenAI 兼容 API 与内置 /admin 监控、聊天、模型管理 Web 面板
- 同一服务器加载 LLM/VLM/OCR/嵌入/重排模型，支持 LRU、钉住与 TTL 管理
- 实验性多 Mac 流水线推理与跨机 Prefill 加速（辅助机可为 NVIDIA GPU Linux 机）

## 适用场景

- 在 Mac 上本地运行 LLM 给编码工具（Claude Code、Codex、Copilot CLI 等）当后端
- 用菜单栏应用管理多个模型的加载、卸载与内存占用
- 本地跑 VLM/OCR 模型做图像与文档输入的推理
- 用多台内存不等的 Mac 组合跑单个大模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4:  LLM inference, optimized for your Mac Continuous batching and tiered KV caching, managed directly from your menu ba
> L100: The server discovers LLMs, VLMs, embedding models, and rerankers from subdirectories automatically. Any OpenAI-com
> L121: Supports text LLMs, vision-language models (VLM), OCR models, embeddings, and rerankers on Apple Silicon.

## 星数曲线

```mermaid
xychart-beta
    title "jundot/omlx 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 23910 --> 26899
    line [24159, 24196, 24271, 24447, 24728, 25043, 25305, 25414, 25516, 25600, 25684, 25774, 25821, 25907, 25956, 25994, 26033, 26098, 26137, 26186, 26236, 26307, 26352, 26410, 26555, 26597, 26650]
```

2026-12-03 24,159 → 2027-01-01 26,650（+2,491）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `7367fab5e6ae` · [字段定义](../../DATASET.md)*
