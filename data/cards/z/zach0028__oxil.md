# zach0028/oxil

⭐ 159 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/zach0028/oxil) · [官网](https://oxil.dev) · 个人维护 · 中文 README

**面向 Apple Silicon 的纯 Rust+Metal 本地 LLM/VLM 推理引擎**

OXIL 是运行在 Apple Silicon（M1–M5）上的低层 LLM 与 VLM 推理引擎，用纯 Rust 编写并内置 Direct Metal 4 内核，以独立二进制形式提供，无 Python 依赖。当前版本运行 Qwen4-35B-A3B 与 Mistral 5 Nano 95B-A7B，支持长上下文 KV 量化、PLE mmap 卸载、NVMe SSD 服务重启恢复、DFlash2/MTP 投机解码、连续批处理，以及照片与视频输入；对外暴露 OpenAI SSE 与 Anthropic /v1/messages 兼容接口。README 给出与 oMLX 0.8.5 的对比基准与质量验证命令，测于 2021 M1 Max 64GB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 独立二进制（oxil-server 约 7.8 MiB），无 Python/transformers 依赖
- 支持 DFlash2 与 MTP 投机解码及 B=1..32 连续批处理
- 原生照片与视频视觉输入（PNG 与 MP4）
- OpenAI SSE 与 Anthropic /v1/messages 兼容接口

## 适用场景

- 在 MacBook 上本地运行长上下文编码代理（如 OpenCode、Claude Code）
- 对本地模型做图片与视频的理解推理
- 在统一内存上量化运行 35B/95B 级模型并复现基准

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Low-level LLM &amp; VLM inference engine pushing Apple Silicon to its limits.
> L31: > **Current scope (`v0.1.9`)**: OXIL runs both **`Qwen4-35B-A3B`** (hybrid GDN + QSA MoE, `1M` `TQ4` context, `PLE`

## 星数曲线

```mermaid
xychart-beta
    title "zach0028/oxil 星数(近 8 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 173
    line [14, 52, 57, 66, 73, 86, 127, 159]
```

2026-12-14 14 → 2026-12-22 159（+145）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1dac06470e70` · [字段定义](../../DATASET.md)*
